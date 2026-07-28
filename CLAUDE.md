# cron-viewer — 项目约定（给 AI 协作时参考）

纯前端、单文件的 cron 表达式解析工具。面向人类的说明见 `README.md`；本文件记录**改代码时必须知道的红线与约定**。项目与同级目录 `../json-viewer`、`../xml-viewer` 保持同一套设计与代码风格。

## 红线（不要破坏）

- **单文件、零构建、零依赖**：全部 HTML / CSS / JS 都在 `index.html` 一个文件里。**禁止**引入打包器（Vite/Webpack 等）、框架（React/Vue 等）、npm 依赖或构建步骤。新增能力用原生 JS 实现。
- **纯前端、无后端**：所有解析与计算在浏览器本地完成，不上传任何数据。
- 主题用根元素 `html.dark` 类切换，配色全部走 `:root` / `html.dark` 里的 CSS 变量。新增颜色请复用已有变量，不要硬编码。
- localStorage 主题 key 固定为 `cron-theme`。

## 文件结构

- `index.html` — 全部代码（结构 + 样式 + 脚本）。
- `favicon.svg` — 蓝紫渐变圆角方块 + 白色 `*/` 标志。
- `.github/workflows/deploy.yml` — GitHub Pages 部署：仓库根即站点根，push 到 `main` 自动部署。
- `README.md` — 面向用户的功能说明与在线访问地址。

## UI 约定

- **按钮文案保持极简**：每个按钮都带 SVG 图标，图标已承担表意，文字尽量短（如「示例」「复制表达式」）。改按钮时沿用这个风格，不要写长句子。
- 工具栏左侧为模式切换（5 段 / 6 段）与操作按钮（示例、复制表达式），右侧为状态统计。
- 页头右侧两个图标按钮：GitHub 源码链接（仓库 `https://github.com/wangruofeng/cron-viewer`，新标签页打开）、深浅色主题切换。

## 解析约定

- 支持标准 5 段与 6 段（带秒）两种模式，由工具栏开关切换。
- 支持 cron 宏：`@yearly`、`@annually`、`@monthly`、`@weekly`、`@daily`、`@midnight`、`@hourly`。
- 非法字段必须红字报错并指明段号与段名，例如“第 2 段（小时）：'25' 超出 0-23”。
- 日期与星期同时受限时采用标准 cron 的“或”语义；任一者为 `*` 时由另一者决定。
- 未来时间表搜索窗口上限为 4 年，超出即报“近 4 年无触发”。

## 在线地址

已部署到 GitHub Pages：https://blog.wangruofeng007.com/cron-viewer/
