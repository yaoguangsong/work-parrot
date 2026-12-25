# 打工鹦鹉 · 宋糊糊（Work Parrot · Mira 插件）

> 一只真绿和尚鹦鹉戴上降噪耳机陪你打工：随 AI 敲键盘、派子任务、制作、等你回复、出错冒烟与完工实时切换 **9 组 24fps 真实动画**与吐槽台词，还能攒葵花籽亲手投喂宋糊糊，附带全桌面悬浮桌宠。零联网、零 Token。

![Work Parrot Cover](./pro.mira/cover.png)

## 核心亮点

- **9 组独立 24fps 动画剧场**：每个状态都是独立画面（无重复套壳），真实绿和尚鹦鹉羽毛质感 + 趣味职场道具。
- **「🌻 喂瓜子」互动循环**：首次打开赠送 3 颗瓜子；AI 每真实完工一轮自动奖励 +1 颗（新的一天库存为 0 时补 1 颗）；点击 **「🌻 喂瓜子」** 触发专属飞籽 → 举爪咔嚓裂壳 → 满足冒爱心动画与吐槽台词，播完自动回到实时状态。
- **「宋糊糊内心 OS」可开关吐槽**：按当前状态随机轮播短句吐槽（右上角 `台词 开/关` 一键持久化）。
- **今日打工账单 & 趣味头衔**：纯本地统计今日开工、已喂与瓜子库存，按完工 + 投喂数解锁 `摸鱼学徒` → `勤劳小绿` → `打工鹦鹉` → `工位卷王` → `赛博鸟神`。
- **双端一体 · 全桌面悬浮桌宠**：随包提供 `1536×2288`（Codex v2 布局）真视频抽帧透明 WebP 精灵图，切换出 Mira 依然浮在桌面角落（含戴耳机敲键盘、电脑冒烟炸毛、歪头问号气泡、大展翅飞扑与 16 向眼神追鼠标）。

## 9 组状态映射

| 状态 | 右侧栏角标 | 画面亮点 | 触发条件 |
|---|---|---|---|
| 悠闲待机 (`idle`) | `发呆` | 麻绳栖木挠爪、理毛、眨眼 | 无运行会话且无待处理事件 |
| 刚刚醒来 (`waking`) | `醒来` | 大展翅伸懒腰抖毛 | 会话由空闲进入运行 |
| 专注敲键盘 (`working`) | `敲键盘` | 戴降噪大耳机双爪狂敲笔记本 | 运行中（`thinking` / `search` / `web` / `other`） |
| 等待子任务 (`subagents`) | `派活` | 鸟王监工 + 3 只分身异步敲键盘 + 纸飞机派发 | 运行中且活动为 `agents` |
| 正在制作中 (`making`) | `制作` | 追随旋转发光星云球 | 运行中且活动为 `files` / `command` / `tool` |
| 等你回复 (`waiting`) | `等你` | 近景歪头盯镜头 + 动态 `… / ?` 气泡 | 会话处于 `waiting` 等待人工回复 |
| 遇到错误 (`failed`) | `出错` | 笔记本冒烟 + 红光警报闪烁 + 炸毛冒汗 | 会话处于 `error`（60 秒窗口） |
| 完工庆祝 (`milestone`) | `完工` | 披绿色毛毡小披风戴星徽庆祝，瓜子 +1 | 会话由运行转为空闲且完成 |
| 咔嚓啃瓜子 (`eating`) | `吃瓜子` | 瓜子飞入 → 咔嚓裂壳 → 满足冒爱心 | 点击 **「🌻 喂瓜子」** 触发（3.6 秒） |

## 三个使用入口

1. **主分屏 / 右侧栏「打工鹦鹉 · 宋糊糊」**：在右侧栏「应用 → 插件页面」或 `Ctrl+K` / `⌘K` 打开，可拖入主工作区分屏常驻看 24fps 实时动画，或钉在右侧栏看状态小字。
2. **收件箱顶栏小弹窗**：点击左侧 **「事项」**（收件箱）顶部栏右侧的 **「宋糊糊」** 按钮，弹出 `360×580` 迷你剧场（零常驻占用）。
3. **全桌面置顶悬浮桌宠**：进入 **设置 → 外观 → 桌面宠物**，选择 **「宋糊糊」** 并点击 **显示**。

面板底部提供默认折叠的 **「状态预览」** 抽屉（3×3 网格），可随时预览全部 9 组动画并一键 **「返回实时」**。

## 权限说明（最小权限）

- `session:read`：读取只读会话摘要（标题、代理名、状态、更新时间、未读标记）。
- `session:activity`：读取运行中会话的粗粒度动作词（`thinking` / `files` / `command` / `search` / `web` / `tool` / `agents` / `other`）。
- **零网络权限**（无 `net`）、**零对话发送**、**零本机命令或文件写入**。瓜子库存与偏好仅保存在本地 `space.storage`。

## English Summary

**Work Parrot (Songhuhu)** is a zero-network, zero-token Mira plugin featuring a real green Monk Parakeet across **9 dedicated 24fps animations**: idle, waking wingspread, headphone keyboard typing, Boss-and-3-clones subagent dispatch with paper planes, starry orb creation, close-up curious waiting bubble, smoking-laptop error alarm, superhero-cape milestone celebration, and interactive sunflower-seed feeding (`+1` seed per completed run). Includes witty inner-monologue quotes, daily stats/ranks, an `inbox.header` compact popover, and a real-frame `1536×2288` Codex v2 desktop pet sprite sheet.

## License

[MIT](./LICENSE) © 2026 yaoguangsong
