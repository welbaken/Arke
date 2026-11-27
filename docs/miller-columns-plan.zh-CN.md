# Miller Columns 功能方案

- 日期：2026-11-27
- 分支：`feature/miller-columns`
- 基线：`main` @ `0af2ba0`（Arke 0.9.2）
- 状态：设计稿，尚未实现

## 1. 结论与范围

Arke 已经有“分栏视图”，但它不是完整的多级 Miller Columns：当前实现只绘制
`父目录 | 当前目录 | 预览` 三栏，父目录通过一次性后台读取获得，当前目录继续使用现有的
`DirService` 和文件操作链路。相关实现见
[explorer_columns.rs](../crates/app/src/explorer_columns.rs#L1-L14)、
[explorer_view.rs](../crates/app/src/explorer_view.rs#L1693-L1712) 和
[explorer.rs](../crates/app/src/explorer.rs#L3155-L3184)。

因此本分支的目标应是**升级现有 `ViewMode::Columns`，而不是再增加第四种视图模式**：

- 首版：把固定两列升级为可增长的祖先目录链，保留现有预览、文件操作、搜索和分屏行为。
- 目标形态：每列拥有独立光标、选择、滚动和加载状态，祖先列也能像 Dolphin 一样接收焦点。
- 非目标：首版不实现压缩包虚拟目录、跨列拖拽、悬停预加载或预览插件系统。

建议首版先交付“完整路径链 + 当前列可操作”，第二阶段再开放祖先列的独立选择与文件操作。
这样能复用 Arke 现有的单目录模型，避免为了多列视图同时重构监听、选择、上下文菜单和拖放。

## 2. 开源参考

以下项目只用于交互和架构参考，不复制其实现代码。Arke 使用 AGPL-3.0，参考项目的许可证不同，
尤其不能直接把 Dolphin 的 GPL-2.0 代码搬入本项目。

| 项目 | 参考点 | 来源 |
| --- | --- | --- |
| KDE Dolphin | 当前目录作为首列；选中目录追加下一列；选文件截断右列；Up/Back 前置父列；每列独立模型、滚动、加载占位与测宽；←/→ 移动焦点；URL、标题、新建和粘贴跟随末列 | [MR !1524](https://invent.kde.org/system/dolphin/-/merge_requests/1524)、[dolphincolumnsview.cpp](https://invent.kde.org/system/dolphin/-/raw/master/src/views/dolphincolumnsview.cpp)、[dolphincolumnpane.cpp](https://invent.kde.org/system/dolphin/-/raw/master/src/views/dolphincolumnpane.cpp) |
| Pantheon Files | `add_location()` 创建列，`truncate_list_after_slot()` 截断后续列，`change_path()` 沿已有链重建目标；链外跳转重置根 | [Miller.vala](https://github.com/elementary/files/blob/a76ae8e2d5457aca53170d4844660724259976fe/src/View/Miller.vala)、[COPYING](https://github.com/elementary/files/blob/master/COPYING) |
| ranger | parent/current/preview 三栏的简单布局；无预览时折叠末列；h/l 导航、H/L 历史、Space 多选 | [view_miller.py](https://github.com/ranger/ranger/blob/master/ranger/gui/widgets/view_miller.py)、[官方手册](https://manpages.debian.org/testing/ranger/ranger.1.en.html) |
| Yazi | Rust 状态分层：`current`、`parent`、`history`、`selected`、`preview` 分离，使用 `Scope` 取消过期任务 | [tab.rs](https://github.com/sxyazi/yazi/blob/main/yazi-core/src/tab/tab.rs)、[LICENSE](https://github.com/sxyazi/yazi/blob/main/LICENSE) |

Dolphin 的 2026 年实现最贴近目标形态；Pantheon Files 适合作为“列链如何追加和截断”的简化对照；
Yazi 适合借鉴异步任务归属和取消思路，而不是照搬其三栏布局。

## 3. 首版交互契约

### 3.1 列链不变量

1. 打开文件夹时，该目录是第一列，不立即枚举整条绝对路径。
2. 在某一列选中一个目录时，在右侧追加该目录；已有同目录列时复用，不重复加载。
3. 选中文件、多选或清空选择时，截断当前列右侧的所有列。
4. 点击链中已有的祖先列，截断其右侧列；点击祖先列里的目录则追加对应子列。
5. Up、Back 或面包屑跳到尚未打开的父目录时，在最左侧补入父列，并标记来的子目录。
6. 侧栏、地址栏或“打开文件所在位置”跳到链外目录时，以目标目录重置首列。
7. 逻辑路径始终取最后一列。标签页标题、路径栏、同步浏览、外部集成接口保持读取逻辑路径。
8. 列链本身不人为截断；可视列数和目录缓存分别设上限，超长路径通过水平滚动查看。

### 3.2 鼠标与键盘

| 操作 | 首版行为 |
| --- | --- |
| 单击目录 | 选中并追加子列；焦点仍在当前列 |
| 双击目录 / Enter | 追加子列并进入该列 |
| 单击文件 | 选中、截断右列并更新预览 |
| 双击文件 / Enter | 用默认程序打开 |
| ← / → | 首版沿用“向父列导航 / 进入选中目录”；第二阶段改为仅移动列焦点 |
| Backspace / Alt+↑ | 回到逻辑路径的父目录 |
| Alt+← / Alt+→ | 后退 / 前进，恢复当时的完整列链 |
| ↑ / ↓ / PageUp / PageDown / Home / End | 在当前列移动 |
| Space | 首版保持 Quick Look；第二阶段再评估是否改为标记选择，避免破坏现有快捷键 |
| Ctrl+A | 只选择当前列，不选择所有祖先列 |
| Esc | 保留现有“关闭预览 → 清筛选 → 清选择”顺序 |
| F5 / Ctrl+R | 刷新当前列；第二阶段刷新所有可见列 |

Windows 的“单击打开”设置继续有效：开启后，目录首次单击即进入，文件首次单击即打开。
拖拽期间不因选择变化立即销毁列，必须等拖放结束后再执行截断。

### 3.3 预览与文件操作

- 预览继续作为独立右栏，不能替代祖先目录列。选目录时显示目录摘要，选文件时显示现有预览。
- 列过窄时先压缩预览，再隐藏预览；目录列改为水平滚动，不把当前列压到不可用。
- 首版只有逻辑末列执行复制、剪切、删除、重命名、上下文菜单和拖放，避免改变现有操作目标。
- 新建文件夹、粘贴等“目的地命令”继续使用逻辑末列。
- 第二阶段开放祖先列操作时，新增 `active_column_path()`，只让选择类操作跟随焦点列；
  目的地命令仍明确使用逻辑末列，并在界面显示当前操作目标。

## 4. 技术设计

### 4.1 状态模型

用 `MillerState` 替换单一 `ParentColumn`，建议结构：

```rust
struct MillerState {
    columns: Vec<MillerColumn>,
    cache: HashMap<PathBuf, CachedColumn>,
    cache_order: VecDeque<PathBuf>,
    epoch: u64,
}

struct MillerColumn {
    dir: PathBuf,
    entries: Option<Arc<Vec<Entry>>>,
    scroll: UniformListScrollHandle,
    request: u64,
    error: Option<String>,
    active_child: Option<Arc<str>>,
}

struct MillerSnapshot {
    paths: Vec<PathBuf>,
    active: usize,
}
```

首版不保存每列独立选择，`active` 固定指向逻辑末列；第二阶段再为每列增加
`cursor`、`selection` 和 `anchor`。祖先路径标记 `active_child` 必须与用户选择分离，
否则程序恢复列链时会误触发导航。

### 4.2 后台加载与过期结果

- 祖先列复用
  [explorer_path.rs](../crates/app/src/explorer_path.rs#L178-L195) 的 `list_blocking()`，
  在后台线程读取，禁止在 UI 线程做文件系统、Shell 或网络调用。
- 逻辑末列继续使用现有 `DirService`，保持 watcher、流式首屏、删除恢复和网络缓存能力。
- 每个列请求带 `epoch + request`；返回时同时校验目录和请求号，快速切换兄弟目录后丢弃旧结果。
- 排序、隐藏文件和扩展名设置变化时，重新读取或重排可见祖先列；首版不维护额外 watcher。
- 祖先列在成为逻辑末列、F5 或文件操作完成后刷新。网络目录失败时保留上次内容并显示过期/错误状态。
- 缓存建议上限 32 个目录；单目录仍保存完整 `Arc<Vec<Entry>>`，渲染继续使用 `uniform_list` 虚拟化。

### 4.3 路径与特殊位置

- 使用 `arke_core::path::parent`，不要用字符串拆分或直接依赖 `Path::parent`。
- SFTP/WebDAV 路径先走 `arke_core::remote::canonical`，避免 URL 与 Windows 路径混用。
- UNC 服务器根的父列应列出共享目录，复用现有 `lists_shares` 和 `NetProbe` 逻辑。
- 驱动器根、回收站、此电脑、压缩包等虚拟位置首版不强行生成祖先列；保留现有单列行为。
- 重命名后按规范化路径和稳定名称重新匹配列，不按异步返回时的数组下标恢复状态。

### 4.4 渲染与布局

- 将
  [explorer_view.rs](../crates/app/src/explorer_view.rs#L1693-L1712)
  的两列容器替换为 `render_miller_columns()`。
- 外层使用水平滚动容器；每列保留独立 `UniformListScrollHandle` 和纵向滚动条。
- 新增或切换活动列后，滚动到该列左边缘；用户手动横向滚动时不要抢回位置。
- 首版沿用
  [explorer_layout.rs](../crates/app/src/explorer_layout.rs#L78-L84)
  的 160–600 px 列宽约束：祖先列使用现有 `parent` 宽度，末列使用 `current` 宽度或填满剩余空间。
- 现有
  [ColumnViewWidths](../crates/app/src/settings.rs#L431-L441)
  保持兼容，不新增第四种视图枚举。第二阶段再增加“适应内容 / 固定宽度”和每列独立宽度。
- 分屏窄窗下允许隐藏预览并水平滚动；共享预览的宽度计算必须纳入列链最小宽度。

### 4.5 历史与会话恢复

现有 [History](../crates/core/src/history.rs#L27-L128) 只保存路径。建议在 Explorer 内维护一份与
history depth 同步的 `Vec<MillerSnapshot>`，不要修改核心 History 的公开语义：

- `NavKind::New`：记录新快照并清空 forward 快照。
- `NavKind::Back` / `Forward` / `Jump`：恢复对应深度的列链。
- `NavKind::Refresh`：只刷新内容，不改列链和历史。

会话序列化在
[SessionTab](../crates/app/src/settings.rs#L242-L259)
中新增可选字段，例如 `column_paths: Vec<PathBuf>` 和 `active_column: usize`。
`panes[0]` 仍保存逻辑末列，保证旧版本和现有工作区代码兼容；新字段缺失时回退到现有单路径恢复。

## 5. 代码接入点

| 文件 | 计划改动 |
| --- | --- |
| [explorer_columns.rs](../crates/app/src/explorer_columns.rs) | 将 `ParentColumn` 升级为 `MillerState`；实现追加、截断、前置、重置、缓存和水平滚动 |
| [explorer.rs](../crates/app/src/explorer.rs) | 替换 `parent_column` 字段和 `AppEvent::ParentColumn`；接入列链快照、导航和键盘行为 |
| [explorer_view.rs](../crates/app/src/explorer_view.rs) | 渲染任意数量目录列；每列独立滚动、加载、错误和空状态 |
| [explorer_layout.rs](../crates/app/src/explorer_layout.rs) | 为多列增加总宽度、可视列、水平滚动和预览让位计算 |
| [explorer_folder_view.rs](../crates/app/src/explorer_folder_view.rs) | 扩展 `columns_move()`：识别任意祖先列和链内跳转，避免列导航触发每文件夹视图切换 |
| [explorer_preview.rs](../crates/app/src/explorer_preview.rs) | 保留独立预览；窄窗时先压缩/隐藏，列宽拖动与预览边缘解耦 |
| [settings.rs](../crates/app/src/settings.rs) / [prefs.rs](../crates/app/src/prefs.rs) | 保持旧列宽兼容；第二阶段增加自适应宽度和会话列链字段 |
| [tests_column_view.rs](../crates/app/src/tests_column_view.rs) | 保留现有列宽测试，新增列链、异步乱序、键盘、历史、窄窗和特殊路径测试 |
| [docs/keyboard.md](../docs/keyboard.md) | 更新列视图的左右键、Backspace 和历史行为说明 |

## 6. 实施阶段

### 阶段 1：完整列链（MVP 核心）

- 引入 `MillerState` 和纯路径链操作函数。
- 渲染任意数量祖先列，支持单击/双击目录、文件预览、水平滚动。
- 保留末列文件操作和现有 `DirService`。
- 覆盖本地目录、驱动器根和基本 UNC 路径。

### 阶段 2：可交付质量

- Back/Forward 恢复完整列链，Last Session 恢复列链。
- 排序、隐藏文件、扩展名、刷新、重命名/删除后的列同步。
- 网络离线、慢目录、权限错误、空目录和加载占位。
- 分屏、窄窗、预览让位、远程路径和大目录性能测试。
- 更新中文/英文界面说明和 changeset。

### 阶段 3：完全 Miller 交互

- 每列独立光标、多选、滚动和焦点。
- ←/→ 仅移动焦点；上下文菜单、复制、删除、重命名、拖放使用活动列。
- 每列自适应宽度或固定宽度、双击分隔线适应内容。
- 压缩包虚拟列、跨列拖拽和悬停预加载按需求再排期。

## 7. 测试与验收

### 自动化测试

- **纯逻辑测试**：追加、复用、截断、前置父列、链外重置、UNC/远程 canonical、超长路径。
- **GPUI 测试**：
  - 连续进入三级目录后显示完整链，选文件后右侧列消失。
  - 快速切换兄弟目录，旧异步结果不能覆盖新列。
  - ←/→、Enter、Backspace、Alt+←/→ 和分屏焦点。
  - 隐藏文件、排序、扩展名设置变化后各列一致。
  - 窄窗水平滚动、活动列入视、预览压缩/隐藏。
  - 重命名、删除、刷新、Back/Forward 和会话恢复。
  - 网络目录离线时保留旧内容并显示错误。
- **性能检查**：首屏不枚举整条祖先路径；10 万文件目录仍只渲染可见行；缓存和请求数有界。

### 验收标准

1. 用户能连续浏览多级目录，整个祖先链保持可见且可水平滚动。
2. 选目录只追加一列，选文件截断右列，快速操作不出现旧目录闪现。
3. 现有详细信息、图标、预览、文件操作和分屏行为不回退。
4. 任何文件系统或网络读取都不在 UI 线程执行。
5. Back/Forward 与重启恢复能重建列链，而不只是恢复最后一个路径。

## 8. 风险与待确认项

- **是否开放祖先列独立操作**：建议放在阶段 3；首版只开放逻辑末列，控制改动面。
- **视图名称**：建议继续使用“分栏 / Columns”，避免新增一套翻译和设置项。
- **祖先列实时性**：首版使用一次性读取 + 显式刷新；若要求实时 watcher，需要扩展多目录监听模型。
- **许可证**：Dolphin、Pantheon Files、ranger 均为 copyleft 项目，只参考设计，不复制代码；
  Yazi 的 MIT 代码若要复用，仍需逐文件检查版权头并保留许可证声明。

## 9. 开发验证命令

实现后按 [CONTRIBUTING.md](../CONTRIBUTING.md#L18-L31) 执行：

```bash
cargo fmt --all
cargo nextest run --workspace
cargo lint
```

本设计稿阶段不修改功能代码，也不声称上述测试已经通过。
