# AGENTS.md

> **【维护约定 · 写给 AI 协作方】**
> 本文件是本项目的 **AI 交接说明书**。**每次完成修改后，请同步更新本文件中的
> 「项目概述 / 目录结构 / 自定义实现说明 / 修改记录 / 未来计划」等章节**，
> 让后续接手的 AI 或开发者无需重新摸索即可继续工作。
> 本条约定本身也应一直保留在本文件中，不要删除。
>
> **关于开源项目文章**：每个开源项目仓库都有自己的 `AGENTS.md`（记录该项目的更新与修改）。
> 维护对应的博客文章前，请先读取该项目仓库的 `AGENTS.md`——详见下文
> 「开源项目文章的维护约定」。

## 项目概述

- 站点名：**韩永发的博客**，地址 <https://thecoolboyhan.github.io>
- 基于 **Hugo + Stack v4** 主题构建的个人博客，托管于 **GitHub Pages**（GitHub Actions 自动部署）。
- 内容以中文为主，涵盖技术读书笔记、算法题解、架构设计、JVM/并发、账务与金融系统等。
- 在主题基础上做了较多自定义：**精选文章 widget、字体与排版、配色、hint/color shortcode、返回顶部、阅读进度条、访问统计**等。

## 技术栈

- **静态站点生成器**：Hugo **Extended**。本地与 CI **统一为 v0.166.0**（`deploy.yml` / `update-theme.yml` 的 `HUGO_VERSION` 是唯一定义处）。
  - ⚠️ **下限 0.158.0，不可下调**：主题 v4.0.3 的 `layouts/baseof.html:2` 与 `layouts/rss.xml:33` 用了
    `.Site.Language.Locale`，该字段自 Hugo 0.158.0 起才存在。低于此版本会导致**全站每一页**渲染失败。
    `deploy.yml` 的 `Verify installations` 步骤里有版本断言，会在构建前拦截。
  - SCSS 编译必须用 **Extended** 版；CI 另外装了 Dart Sass 1.97.1。
- **主题**：`CaiJimmy/hugo-theme-stack` **v4**（通过 Hugo Modules 引入，见 `go.mod`、`config/_default/module.toml`）
- **样式**：SCSS，自定义覆盖集中在 `assets/scss/custom.scss`
- **部署**：GitHub Actions → GitHub Pages
- **语言**：中文（`defaultContentLanguage = "zh"`，`hasCJKLanguage = true`）
- **评论**：Giscus
- **脚本**：Python3（`scripts/format_posts.py`、`scripts/optimize_images.py`、`scripts/cover_to_webp.py`）

> ✅ **时区**：`config.toml` 已显式设置 `timeZone = "Asia/Shanghai"`，CI 里的 `TZ: Europe/Oslo`（starter 遗留）已删除。
> 本地与线上日期渲染保持一致。**不要再删掉 `timeZone`，也不要重新引入 `TZ` 环境变量。**

## 目录结构（只看自定义/关键部分）

```text
config/_default/
  config.toml            # baseurl / 语言 / 时区（timeZone）/ 分页（pagerSize）/ timeout（5m）/ RSS limit
  params.toml            # 侧边栏、文章、widget、评论、图片派生宽度等（主要改动文件）
  module.toml            # 引入 Stack 主题
  _languages.toml / menu.toml / markup.toml / permalinks.toml / related.toml
assets/
  img/avatar.webp        # 侧边栏头像（400x400 WebP，45 KB）
  scss/
    custom.scss            # 【全部自定义样式】按编号分节，见文件内注释
layouts/
  _markup/
    render-image.html    # 【覆盖主题】远程图片直连、不再下载到本地（见「5. 图片处理」）
  _partials/
    widget/featured.html # 【自定义】精选文章 widget
    article/components/links.html  # 【覆盖主题】links 页卡片：项目地址（.link-website）+ 可选代码仓库直链（.link-repo）
    article/components/content.html # 【覆盖主题】仅给带 links 的页面加 has-links 类（便于只对该页正文链接做强调）
    article/components/photoswipe.html # 【覆盖主题】只保留主题 gallery.ts 的画廊布局，移除仅支持本地图的 PhotoSwipe（见「7. 点击图片放大」）
    head/custom.html     # 【自定义】代码字体 JetBrains Mono（jsDelivr CDN）
    footer/custom.html   # 【自定义】品牌渐变条 / 不蒜子统计 / 阅读进度条 / 返回顶部 / 图片灯箱 DOM+JS
  shortcodes/
    hint.html            # 【自定义】提示框 {{< hint "tip" >}}
    color.html           # 【自定义】文字颜色 {{< color "red" >}}
  partials/extend-footer.html  # 空占位文件
scripts/
  format_posts.py        # 文章批量排版 / 错别字修复
  optimize_images.py     # 压缩 content/ 下图片（保持文件名与格式不变）
  cover_to_webp.py       # 把大体积封面图迁移为 WebP 并同步 front matter
.github/workflows/       # deploy.yml（构建部署）、update-theme.yml（每日更新主题，推 ci/update-theme 分支）
content/post/            # 文章（中文）
static/                  # 静态资源（favicon.png，180x180）
```

## 本地运行

```bash
hugo server -D          # 预览：http://localhost:1313/
hugo --quiet            # 构建校验（不启动服务）
```

## 内容规范

- 文章存放于 `content/post/`，按系列或日期组织（部分目录为 page bundle：`index.md` + 图片）。
- **「精选文章」通过 front matter 标记**：当前 **30** 篇文章在 `categories` 中包含 `精选`；**`tags` 中 0 篇**（`params.toml` 配的却是 `taxonomy = "tags"`，靠 `featured.html` 的回退逻辑兜住）。
- 可设置 `series: ["系列名称"]` 启用系列关联；`slug` / `permalink` 可固定链接（站内已有多篇使用）。
- **注意**：不写 `slug` 时，文章的 URL 会由**标题**生成（`post = "/p/:slug/"`）。新增文章若希望 URL 干净，请显式设置 `slug`。
- **`content/page/links/index.md`**：开源项目导航页（侧边栏「开源项目」菜单），用 front matter 的 `links` 数组渲染卡片，
  每项支持 `title` / `description` / `website` / `image` / `repo`（除 `title` 外均可留空）。
  `website` 是整张卡片的主链接（主要项目指向本站介绍文章）；`repo` 是**可选的第二链接**，在卡片下方显示可点击的「代码仓库」直链。
  已固定 `slug: links` 以保持 `/links/` 地址不变。
- **开源项目官网文章**（均为 page bundle，URL 用显式 `slug`；有仓库截图的放同目录，无截图的纯文字）：
  - `content/post/fishing-funds/index.md` → `/p/fishing-funds/`（`banner.png` + `1~3.png`）
  - `content/post/type-text-injector/index.md` → `/p/type-text-injector/`（`gui-preview.png`）
  - `content/post/xiaomi-watch-s3-diy/index.md` → `/p/xiaomi-watch-s3-diy/`（`preview-banner.png` / `roulette-s3.png` / `minimal-s3.png` / `daynight-day.png` / `daynight-night.png`）
  - `content/post/ai-platform/index.md` → `/p/ai-platform/`（仓库无截图，纯文字）
  - `content/post/dmla-mps-lab/index.md` → `/p/dmla-mps-lab/`（仓库无截图，纯文字）
  - 这几篇同时也是 links 页「主要项目」卡片的落地页。
- 图片建议放文章目录内或 `static/`；主题已开启 imageProcessing。

### 开源项目文章的维护约定（重要）

- 每个开源项目仓库（`thecoolboyhan/<项目名>`）都会维护**自己的 `AGENTS.md`**，其中记录该项目的更新、修改、已知坑与当前状态。
- **维护对应的博客文章前，先读取该项目仓库的 `AGENTS.md`（配合 `README.md` / `CHANGELOG.md`）**，
  据此同步更新文章内容与配图，避免博客文章与项目实际脱节。
- **项目侧仓库的 `AGENTS.md` 是「项目真源」**；本文件只负责记录「文章 ↔ 仓库」的映射与同步约定。
- 文章 ↔ 仓库对应关系（五个仓库均已自带 `AGENTS.md`）：
  - `content/post/fishing-funds/index.md` ↔ <https://github.com/thecoolboyhan/fishing-funds>
  - `content/post/type-text-injector/index.md` ↔ <https://github.com/thecoolboyhan/type-text-injector>
  - `content/post/xiaomi-watch-s3-diy/index.md` ↔ <https://github.com/thecoolboyhan/xiaomi-watch-s3-diy>
  - `content/post/ai-platform/index.md` ↔ <https://github.com/thecoolboyhan/ai-platform>
  - `content/post/dmla-mps-lab/index.md` ↔ <https://github.com/thecoolboyhan/dmla-mps-lab>

- **新增开源项目文章时**：按同样结构建 page bundle（`index.md` + 真实截图）+ 显式 `slug`，
  在 `content/page/links/index.md` 加卡片，并**回到本表补一行映射**。
- **项目有更新时**：先在项目仓库更新其 `AGENTS.md` / `CHANGELOG.md`，再回来同步博客文章（正文、版本号、截图、命令）。

## 脚本工具

### `scripts/format_posts.py`

文章批量排版与错别字修复脚本，仅作用于非代码块区域，安全可复现。

```bash
python3 scripts/format_posts.py --dry          # 预览改动（不写文件）
python3 scripts/format_posts.py                # 实际应用修改
python3 scripts/format_posts.py --file content/post/xxx.md   # 只处理单个文件
```

功能：压缩连续空行（最多 1 行）、标题/列表前后补空行、基于词典修复常见错别字（代码块完全保护）。

### `scripts/optimize_images.py`

压缩 `content/` 下的 PNG/JPG，**保持文件名与扩展名不变**，因此不需要改动任何文章引用。
依赖 Pillow（`pip3 install Pillow`）。

```bash
python3 scripts/optimize_images.py --dry    # 预览
python3 scripts/optimize_images.py          # 实际写入
```

策略：超过 1600px 的先等比缩放 → PNG 转 8-bit 调色板量化（256 色，带 alpha 的走 FASTOCTREE）→
JPEG 用 `quality=82` 重编码 → 压缩后反而更大的文件自动跳过。默认只处理 ≥250 KB 的图。

### `scripts/cover_to_webp.py`

把**体积较大的封面图**（书籍封面等照片类 PNG）迁移为 WebP，并同步更新 front matter 的 `image` 字段。
照片类 PNG 即便量化到 256 色仍有 1 MB+，WebP 通常只有 1/10。

```bash
python3 scripts/cover_to_webp.py --dry    # 预览
python3 scripts/cover_to_webp.py          # 实际执行
```

默认只处理 **≥700 KB** 的封面；体积略低于阈值但确实是照片类、且转换收益显著时，
用 `--min-kb` 调低阈值（如 652 KB 的封面用 `--min-kb 500`）。`--dry` 不会留下 WebP 产物。

三重安全约束（任一不满足即跳过并报告，不会写坏文章）：

1. 该图片**只能**被 front matter 的 `image:` 引用；正文若出现 `![](x.png)` 或 `<img src="x.png">` 则跳过；
2. 转换后体积未降到原来的一半则跳过并删除产物；
3. front matter 的 `image:` 必须精确等于该文件名才替换（只替换 1 处）。

> 新增文章时若放了照片类封面，建议直接存 WebP 并在 front matter 写 `image: xxx.webp`。

## 配置要点

- 分页大小：`config/_default/config.toml` 的 `pagerSize`（当前 20）。
- 时区：`config.toml` 的 `timeZone = "Asia/Shanghai"`（**必须保留**）。
- 语言标签：`config.toml` 的 `locale = "zh-cn"`。
  ⚠️ **不要再写 `languageCode`**——自 Hugo 0.158.0 起已更名，每次构建都会打 deprecation WARN；
  且主题 v4.0.3 的 `baseof.html` / `rss.xml` 依赖的 `.Site.Language.Locale` 就是随这次更名新增的字段
  （这也正是上一条记录里 Hugo 版本下限事故的根因）。
- 配色 / 排版：**全部集中在 `assets/scss/custom.scss` 第 0 节「设计令牌」**，
  改动前务必先读「2.1 CSS 变量纪律」。
- RSS：`config.toml` 的 `[services.rss] limit = 20` + `params.toml` 的 `rssFullContent = false`。
- 图片派生宽度：`params.toml` 的 `[imageProcessing.content] widths = [800, 1400]`
  （主题默认 `[800, 1600, 2400]`，每张图会多生成 1 份大图）。
- 首页 widget 列表：`config/_default/params.toml` 的 `[[widgets.homepage]]`。
- 评论：Giscus（需仓库开启 Discussions），见 `params.toml` 的 `[comments.giscus]`。
- 代码高亮：Chroma，已配置行号、`tabWidth=4`；代码字体 JetBrains Mono。
- 代码复制按钮文案：`params.toml` 的 `[codeblock]`。

## 自定义功能与关键实现

### 1. 精选文章 widget（`layouts/_partials/widget/featured.html`）

- 在 `params.toml` 中通过 `[[widgets.homepage]] type = "featured"` 启用，参数在 `[widgets.homepage.params]`：
  `title` / `taxonomy` / `term` / `limit` / `groupBy` / `icon` / `showLink` / `uncategorizedName`。
- **取数逻辑**：
  - 优先在 `tags` 中查找 `term`（默认「精选」）；**tags 中没有时回退到 `categories`**。
  - 按日期倒序（`.ByDate.Reverse`）。
  - `limit = 0` 或不填 = **显示全部**；`limit > 0` 才用 `first` 截断。
- **分组（`groupBy`）**：把相关文章排到一起，组标题为分组名。
  - `none`：不分组（纯日期倒序）；`category`（当前默认）：按「第一个非精选分类」分组；
    `series`：按 front matter `series` 分组；`auto`：有 series 用 series，否则用分类。
  - 没有系列/分类的文章归入 `uncategorizedName`（默认「其他」）。
  - 组的先后顺序 = 该组内最新文章的日期顺序；组内按日期倒序。
  - 模板实现：先为每篇算「分组键」，再按出现顺序输出分组（见 `featured.html` 的 `$items` / `$order`）。
- **渲染**：**仅显示文章标题**（已去除封面图与日期）；标题链接到文章，`title` 属性做悬浮提示。
- **样式**：`custom.scss` 第 22 节。固定 `50vh` 高、列表内部滚动（变量 `--featured-box-h`），标题字号 **1.6rem** 且自动换行；
  顶部图标 + 标题用 `.featured-header` 横排（`display:flex` + `align-items:center`）；
  分组样式 `.featured-group` / `.featured-group-title`（组内紧凑、组间留白、标题右侧细分隔线）。

### 2. 字体与排版（重要换算坑）

- 主题 `html { font-size: 62.5% }`，因此 **1rem = 10px**（不是 16px）。
- 参考字号：正文/`body` **1.6rem(16px)**、文章列表标题 **1.8rem(18px)**、普通 widget 文本 **1.4rem(14px)**。
- 在 `custom.scss` 写 `rem` 时务必按此换算，否则会明显偏小（曾出现 1rem=10px 过小的问题）。

### 2.1 CSS 变量纪律（⚠️ 改样式前必读，历史上最大的坑）

1. **引用主题变量时绝不要写 fallback 值。**
   主题一定会定义该变量，`var(--accent-color, #6a8cff)` 里的 `#6a8cff`
   **永远不会生效**，却会让人误以为生效了——本项目曾因此产生 14 处死样式。
   需要新颜色 → 在 `custom.scss` 第 0 节「设计令牌」里定义自己的变量，再引用。
2. **改配色只改第 0 节一处**，其余位置一律引用变量。深浅两套值在
   `@mixin dark-tokens` / `dark-text-colors` / `dark-hint-bg` 里各写一次。
3. **覆盖前先确认变量真实存在**（避免重蹈第 1 条的覆辙）：
   ```bash
   hugo --quiet && grep -oE '\-\-[a-z0-9-]+:' public/scss/*.css | sed 's/.*css://' | sort -u
   ```
4. 深色令牌有两处入口，**都要保留**：
   - `:root[data-scheme="dark"]` —— 用户手动切深色；
   - `@media (prefers-color-scheme: dark) :root:not([data-scheme="light"])` —— 无 JS 兜底。
   主题的内联脚本在 `<body>` 首个子节点处**同步**执行
   （`document.documentElement.dataset.scheme = "dark" | "light"`，属性总是显式设置），
   所以显式浅色模式下不会误命中深色令牌，且不会闪白。

### 2.2 已定制的排版（改动前先了解现状）

- **标题字号阶梯**：主题 v4 **完全没有**标题字号定制（浏览器默认导致 h4 与正文同大、
  h5 反而比正文小）。已在 `custom.scss` 补h1~h6 = `1.9 / 1.55 / 1.3 / 1.12 / 1 / 0.95em`，
  左侧竖线宽度随层级递减并**同步补偿 `padding-inline-start`**，保持所有标题文字左边界一致。
- **中文排版**：`text-align: justify` + `text-justify: inter-ideograph`、`line-break: strict`、
  `hanging-punctuation: allow-end`、`text-autospace: normal`（中英文自动间距，低版本浏览器忽略）。
  代码块 / 表格 / 提示框 / 引用块通过 `:is(...)` 改回 `text-align: left`，避免被 justify 拉伸。
- **代码块**：主题给 `pre` 设了 `word-break: break-all`，会让长代码行硬折行、
  导致 `overflow-x: auto` 永远不触发（横向滚动条出不来）。已覆盖为 `word-break: normal` + `white-space: pre`。
- **列表**：站内列表极密集（无序 ~3000 条、有序 ~1800 条），原先完全走浏览器默认值。
  已补缩进、间距、`li::marker` 强调色、嵌套层级降权、任务列表复选框对齐。
- **对比度**：正文/引用/日期/行内代码/链接均已按 WCAG AA 校准（深浅两套值都 ≥4.5:1，
  行内代码由原先深色下 2.4:1 提升到 6.9:1）。
- **主题色**：浅色 `#4263eb` / 深色 `#a8bcff`（覆盖主题默认的 `#34495e` / `#ecf0f1`——后者在深色下近乎纯白，
  导致标题竖线、正文链接与正文几乎同色）。渐变条等统一走 `--brand-gradient`。

### 2.3 内容排版与配色规范（写文章 / 改文章前必读）

全站 36 篇精选文章已完成排版与配色改造，共 **422 处语义着色**。

#### 配色语义（全站固定，不要自创）

| class | 语义 |典型用途 |
| --- | --- | --- |
| `text-red` | 风险 / 错误做法 / 禁止 / 坑 / 缺点 | 「会导致…」「不能…」「❌」 |
| `text-yellow` | 注意事项 / 边界条件 / 易混淆前提 | 「特殊情形」「前提是…」 |
| `text-blue` | 核心机制 / 关键定义 / 原理 | 「本质是…」「关键在于…」 |
| `text-green` | 优势 / 推荐做法 | 「更高效」「建议…」 |
| `text-gray` | 中性术语首次定义 | 灰度术语首现 |

**密度参考**：约每 400 字 1 处；同一小节不超过 2 处。
**优先级**：能用 `**加粗**` 解决就不要上色，颜色只承担语义分类。

#### 四条写法铁律（都是实际踩过的坑）

1. **不要用 `<font color="red">`**—— 废弃标签，且颜色写死不随深色模式切换。
   用 `<span class="text-red">**文字**</span>`（内部Markdown 会被正常解析）。
2. **列表标记必须留在 `span` 之外**。写成 `<span class="text-red">**- 列表项**</span>`
   会让整行被span 包住，**列表结构直接失效**。正确写法：`- <span class="text-red">**列表项**</span>`。
3. **`**小标题：**内容`** 中若 `**` 紧贴字母/数字/汉字，**整段都渲染不出来**
   （Markdown 要求右闭合符后接空白/标点/行尾）。必须写成 `**小标题：** 内容`（中间留空格）。
4. **Markdown 表格必须紧凑**：表头 / 分隔行 / 数据行之间**不能夹任何空行**，
   否则整张表退化成裸 `<p>|...` 段落（Goldmark 不认）。2026-11-24 全站修复了 1079 处此类空行。

> 2026-10-10 的批量改造中，因脚本把整条列表项连同 `- ` 一起包进 `span`，
> 一次性破坏了 13 处列表结构；已全部修复并加入脚本校验。

#### 相关脚本

- `scripts/enhance_posts.py` —— 通用排版结构优化（松散列表合并、标题层级跳级修正）。
  规则保守、带 5 道结构自洽校验（标签配对、加粗配对、说明段落非列表项等）。
  `--dry` 预览，`--all` 覆盖非精选文章。
- `scripts/format_posts.py` —— 原有脚本，错别字词典**未包含**本文档提到的那些词，
  上面的错别字是单独修的，不要指望它。

### 3. 视觉 / 交互增强（`custom.scss` + `footer/custom.html`）

- 顶部品牌渐变条、阅读进度条、返回顶部按钮（JS 在 `footer/custom.html`）。
- 不蒜子访问统计（国内可用，无需账号）。
- 文章卡片 / 标签胶囊 hover 动画、自定义滚动条、表格 / 引用块 / 代码块美化。
- hint 提示框（`note/info/tip/success/warning/danger`）与文字颜色类（`.text-red` 等）。
- **所有 hover 效果都包在 `@media (hover: hover)` 里**：触屏上 `:hover` 会「粘住」，
  图片点一下就永久保持放大态。
- **可访问性**：`:focus-visible` 键盘焦点框、`prefers-reduced-motion: reduce`（关闭动画与位移）、
  `@media print`（隐藏侧栏/按钮/评论，打印时展开外链地址，代码块与表格不跨页断裂）。
- **正文外链标识**：`a[href^="http"]::after` 加 SVG mask 图标，站内域名自动排除。

### 4. 图片处理与体积控制（`layouts/_markup/render-image.html` + 两个脚本）

**这是本项目体积控制的重点，改图片相关配置前务必先读本节。**

- **本地图片**：走 Hugo 原生 `imageProcessing`，派生宽度由 `params.toml` 的
  `[imageProcessing.content] widths = [800, 1400]` 控制（`srcset` 最大项始终是原图）。
- **远程图片**：`render-image.html` 覆盖了主题同名文件，**对 `http://` / `https://` / `//` 开头的图片
  直接输出原URL**，不调用 `helper/image`（也就不会触发内部的 `resources.GetRemote`），也不生成 srcset。

  为什么必须这样：主题默认会把正文里所有外链图床图片**下载一份到本地并全量发布到 public 根目录**
  （实测 778 个文件 / 139 MB，占 public 的 88%），而且构建成败取决于外部图床
  （实测 gitee / helloimg / camo.githubusercontent.com 均有403 或解析失败，那些图在页面上直接是坏图）。

- **新增图片建议**：照片类封面直接存 WebP；`optimize_images.py` 保持文件名不变可安全批量压缩；
  `cover_to_webp.py` 用于把已有的大封面迁移为 WebP（会自动同步 front matter）。

### 5. 评论 / 代码

- 评论为 Giscus，配置 `params.toml` 的 `[comments.giscus]`（仓库需开启 Discussions）。
- 代码高亮 Chroma，行号、`tabWidth=4`；代码字体 JetBrains Mono 由 `head/custom.html` 引入。

### 6. links 页卡片双链接（`links.html` + `custom.scss` 第 27 节）

- 卡片整体是 `<a href="{{ $link.website }}">`，**不能在内层再嵌 `<a>`**；因此可选的 `$link.repo` 必须渲染在外层 `</a>` 之后、`</article>` 之内，用 `.link-repo` 包一层独立链接。
- 5 张「主要项目」卡片的 `website` 指向本站介绍文章、`repo` 指向对应 GitHub 仓库；「学习 / 其他仓库」的 `website` 本身就是 GitHub 地址，无需 `repo`。
- 未设置 `repo` 的卡片输出不变。新增或修改卡片时，回到「文章 ↔ 仓库」映射表核对地址，并在正文补一段项目说明与链接清单。

### 7. 点击图片放大（`photoswipe.html` + `footer/custom.html` + `custom.scss` 第 5.1 节）

- **背景**：主题 Stack v4 自带 PhotoSwipe，但 `gallery.ts` 只给带 `.gallery-image` 的**本地图片**
  加灯箱入口；本项目 `render-image.html` 让远程图床图片直连且不输出该 class，
  而站内绝大多数正文图是远程图 —— 主题灯箱对它们完全不生效。
- **做法**：
  - 覆盖 `layouts/_partials/article/components/photoswipe.html`：保留 `gallery.ts` 的
    `figure` 画廊布局，**移除** PhotoSwipe 的 CDN 脚本与样式（不再依赖 jsdelivr）。
  - `footer/custom.html` 末尾新增 `#lightbox` 结构与原生 JS：事件委托监听
    `.article-content img` 点击 → 打开遮罩显示原图（`img.src` 始终是原图 permalink，
    srcset 只影响页面内展示）；支持 Esc 关闭、←/→ 切换、点击遮罩关闭、焦点恢复、
    body 滚动锁定、图注与「第 N / 共 M 张」计数。
  - `custom.scss` 第 5.1 节：固定深色遮罩上的样式（不随主题切换故不引用主题变量），
    `@media (hover: hover)` 的 hover、`@media (max-width: 767px)` 与 `@media print` 适配。
- **注意**：灯箱 DOM 位于 `</footer>` **之后**（`fixed` 定位不受 footer 影响）；
  事件委托是为了兼容 `gallery.ts` 运行后把 `img` 重构成 `figure > a > img` 的动态 DOM。
  新增图片只要写在正文 `.article-content` 内就自动可点击放大，无需额外标记。
- **v2 升级（2026-12-02）**：灯箱已重写为缩放/平移/手势版（滚轮/双击/捏合缩放、
  拖拽平移、单击图片或空白退出、底部 −/±/重置工具栏），脚本与样式在
  `footer/custom.html` + `custom.scss` 第 5.1 节。同日加 **FLIP 过渡动画**：
  打开时大图从被点击缩略图位置飞行居中（`flyDelta`/`setFly`，图片未加载完则
  `onload` 后起飞），关闭时反向飞回（仅在未缩放且缩略图在视口内时飞行）；
  翻页切换有 `lb-swap` 轻淡入。改这段先读注释里的 FLIP 时序，别破坏
  「reflow 锁起点 → .animate 开过渡 → transform 置空」三步。

### 8. Mermaid 图表（主题内置，`custom.scss` 第 32 节仅打印补充）

- **结论：无需任何项目侧代码**。主题 Stack v4.0.3 已内置完整 mermaid 支持，正文直接写
  ```` ```mermaid ```` 围栏即可：
  - 主题自带 `layouts/_markup/render-codeblock-mermaid.html`：输出
    `<pre class="mermaid" style="visibility:hidden">` 并 `Store.Set "hasMermaid"`；
  - `single.html:41` 挂载 `article/components/mermaid` partial（仅当 `hasMermaid`），
    按需加载 `mermaid@11` UMD（jsdelivr）+ 主题 `ts/mermaid.ts`；
  - 内置能力：加载转圈动画（`.mermaid:not([data-processed])`）、图卡容器
    `.mermaid-wrapper`、右上角 **Expand 全屏按钮**（panzoom 缩放，懒加载 CDN）、
    深浅色双渲染缓存并随 `onColorSchemeChange` 切换、`%%transparent%%` 注释指令；
  - 可调参数：`params.article.mermaid`（`lightTheme` / `darkTheme` /
    `transparentBackground` / `securityLevel` / `htmlLabels` / `look` / `fontSize` /
    `curve` / `maxTextSize` / `maxEdges` 等，均有合理默认值，不配也能用）。
- **项目侧唯一保留**：`custom.scss` 第 32 节打印规则（`.mermaid-wrapper` 不跨页断裂），
  主题未提供 `@media print` 适配。
- **⚠️ 已知限制**：主题只把加载器挂在 `single.html`。若将来在 **page 型布局**
  （如 about / links）正文中放 mermaid 图，需自建对应布局并手动 include
  `article/components/mermaid` partial，或覆盖布局。
- **历史包袱（已清理）**：2026-11 中断会话曾手写自定义 render hook + footer ESM 加载器 +
  全套容器样式，与主题内置功能重复（导致每页下载两份 mermaid：ESM + UMD）。
  2026-12-02 验证主题内置方案后已全部移除。**不要再往 `footer/custom.html`
  加 mermaid 加载脚本**。
- **皮肤（2026-12-02 新增）**：图表配色由 `custom.scss` 第 35 节 CSS 变量皮肤控制
  （`--mmd-node-fill` 等，`!important` 覆盖 mermaid 内联样式），
  随第 9 节的 `data-style` 与深浅色**自动联动，无需 JS 重渲**。
  同日升级：流程图节点按出现顺序**循环六色色盘**（`--mmd-c1..c6` + 描边 `c1s..c6s`，
  `@for` 生成 `.nodes > .node:nth-of-type(6n+i)` 规则；default=马卡龙、pixel=M3 tonal
  六色、glass=统一半透白+iOS 发丝描边循环色；深色各有对应暗色调）。
  ⚠️ 时序图 actor 因 top/bottom 成对同父、nth 会错位，**故意不分色**（走通用单色）。

### 9. 视觉风格皮肤（Pixel / Liquid Glass / White / 原样，`head/custom.html` + `footer/custom.html` + `custom.scss` 第 33/34/36/40-42 节）

- **机制**：`<html data-style="pixel|glass|white">` × 既有 `data-scheme` 深浅色；
  **默认策略（2026-12-03 调整，此前为 Pixel）**：localStorage 从未存过 `colorStyle`
  的新访客默认 **White**（纸墨终端风，用户钦点门面）；显式选「默认」（存
  `'default'`）才回到主题原样。三处协同：
  - `head/custom.html`：首屏绘制前读 `localStorage.colorStyle` 同步写 `data-style`，防闪烁；
    ⚠️ 默认值兜底（s===null 与 catch 分支）现为 `'white'`，改动只在这一个文件；
  - `footer/custom.html`：`.style-switcher` 四键胶囊（JS 会把它搬进侧栏
    `.menu-bottom-section`，与暗色模式开关同区），点击写属性 + localStorage +
    广播 `document` 级 `styleChange` 事件；
  - `custom.scss` 第 33 节（Pixel/M3：Google 灰蓝 + 28px 大圆角 + 胶囊菜单 +
    去标题竖条 + M3 阴影）、第 34 节（Glass：光斑背景 `body::before` +
    半透明卡片 `backdrop-filter` + 高光内衬 `::after` + iOS 蓝）、
    第 40 节（White：omarchy.org white 皮肤复刻，详见下方专条）、
    第 36 节（切换器 UI，注意玻璃风 active 态需更高优先级规则保住强调色底色）。
- **White 皮肤专条（2026-12-03 起升级为独立主题级实现）**：
  - **文件布局**：样式全部独立在 `assets/scss/white.scss`（W40-W48 章节），由
    `custom.scss` 末尾 `@import "white.scss"` 引入（编译顺序靠后，同权重天然压过主题）；
    模板层新增 `layouts/home.html`（overlay 主题 home + 插入 hero partial）与
    `layouts/_partials/white/hero.html`（hero + 精选轮 + 交互 JS）。
    ⚠️ 主题升级时需 diff 上游 home.html 变更（overlay 仅 20 行，风险低）。
  - **布局骨架（W43 系列）**：左栏顶栏化——sticky 56px+（实测 ~101px 含内边距）、
    毛玻璃白底 92%+blur、发丝底边、菜单横排（⚠️ 主题 `.menu li a` 有 width:100%
    侧栏遗留，顶栏必须还原内容宽，否则 li 撑满溢出屏幕——W43.3 踩坑实录）；
    右栏 = 首页站点分区（3 列白卡网格 + #f5f5f5 斜马底 + 负 margin 出血），
    文章页右栏 = sticky TOC 卡；featured widget 在 white 首页隐藏（轮播接管）。
  - **hero（W44）**：像素字标 "HAN"（3×5 像素字 SVG rect 逐个 45ms 延迟绘制 +
    hover 重绘）、tagline chip、打字机标题（JS 65ms/字 + 1.1s step-end 光标）、
    双 CTA（实心黑/描边）；精选轮 = 16/9 卡（helper/image 的 Resource.Resize
    "640x webp"）+ 底部黑渐变题注 + hover 聚焦变暗 + 拖拽滚动 + 进度条（可反拖），
    全部 JS 在 `data-style!=='white'` 时直接 return，reduced-motion 静态降级。
  - **仅浅色**：`[data-scheme=dark]` 整套 token 原样重复；chroma 语法色用双属性
    选择器压主题深色彩虹盘；W48 清扫品牌渐变残留（头像装饰条 ::before、
    `.sidebar header .site-avatar img` 高特异性 accent 环——必须同路径覆盖）。
  - **Sass 坑**：CSS `min(34rem,72vw)`/`min(86vw,42rem)` 混单位会被 Dart Sass
    当 Sass 函数求值报 Incompatible units，必须 `#{}` 插值（W44 踩过，构建直接失败
    且 --quiet 下无输出）。
  - 联动：Mermaid 灰盘（W41）、目录胶囊元素级重写（W40.5，第 39 节元素自身声明
    压祖先）、进度条 2px 纯黑、切换器直角 + active 黑底白字、reveal 兜底
    （IO 未触发 2.6s 强制显形，防无头/异常环境内容永久隐形）、打印隐藏 hero/rail。
  - ⚠️ 无头验证结论：token/measure/语法色全部 DOM 探针实测通过；hero 打字机/
    reveal 需 setTimeout 3s+ 后读（立即读为时序误报）；深滚动截图空白帧限制依旧，
    轮播视觉用「注入隐藏 hero 样式」变体上移首屏核对。
  - **v3 增补（同日，W49）**：hero 像素场背景 canvas（field 色阶呼吸星粒+彗星，
    rAF 带离屏/隐藏暂停，reduced-motion 静态单帧）、轮播左右导航按钮（两端
    disabled）、列表封面 30rem、hero-rise stagger、顶栏滚动态描边
    （`data-scrolled` 属性由 JS 维护，CSS 响应）。
  - **v4 增补（同日，W50/W51）**：切肤擦除转场 theme-split-wipe（全局 view
    transition，⚠️ 作用于所有皮肤切换且无头环境需幂等兜底，见 Changelog v4）；
    字标斜波重绘（rect `--d`=x+y，加载/hover/leave 三态，mark-draw-back 变体）。
- **皮肤纯 CSS 变量覆盖**，全部走主题 `:root`/`[data-scheme=dark]` 变量体系，
  不新增 DOM；新增风格=复制一个 `html[data-style=xxx]` 块即可。
- **回退三件套**：第 30 节 reduced-motion（动画归零，FLIP 同样被压掉）、
  第 37 节打印强制浅色实底、第 38 节 reduced-transparency 玻璃降实底。
- **⚠️ 注意**：
  - 玻璃风 `backdrop-filter` 大面积使用，低端移动设备可能掉帧（可接受，未做降级）；
  - 主题每日 `update-theme.yml` 若改版，两节皮肤依赖的变量名需复查；
  - 切换器 JS 依赖 `.menu-bottom-section` 存在（主题 v4 侧栏结构）。

### 10. 目录滑块（`layouts/_partials/widget/toc.html` + `footer/custom.html` + `custom.scss` 第 39 节）

- 文章页右侧目录 = **经典文字列表原样保留**（主题 scrollspy 继续负责层级与
  当前小节加粗高亮）；叠加其上的是一枚**半透明「选中胶囊」**（`.toc-marker`，
  absolute 于 `#TableOfContents`，z-index 2 盖在文字行上方但底色半透明不挡字），
  始终停在正在阅读的小节那一行。
- 几何：量**链接自身的行框**（`item.line`），不是 `li`——li 含嵌套子列表，
  量它会得到覆盖整个子树的巨型胶囊（v3 实测踩过）。胶囊高=行框 +12px、最小 34px。
- 交互：按住胶囊上下拖=实时掠过各行并即时滚动（`behavior:'instant'` 防主题
  smooth 劫持，拖拽期间挂 `.no-anim` 关过渡保证跟手）；松手吸附该行平滑微调；
  ↑↓/Home/End 键盘切小节；`role=slider` + `aria-valuemin/max/now`。
  当前小节判定阈值 **150px**（v3.3：标题进入视口顶部 150px 内即算到达，
  修复"胶囊慢一节"；主题 scrollspy 加粗阈值是 20px，胶囊比加粗略提前属预期）；
  滚动更新走 `schedule()`=rAF + 64ms setTimeout 双通道兜底（后台标签页 rAF 挂起也能更新）。
- 动效（v3.2 提速）：位移走 `transform: translateY(var(--toc-y))`（合成器线程），
  曲线 `--toc-spring: cubic-bezier(0.22,1.12,0.36,1)`，transform 0.26s / height 0.22s；
  拖拽期间挂 `.no-anim` 即时跟手；hover/拖拽的 scale 必须与
  `translateY(var(--toc-y))` **复合书写**，直接覆盖 transform 会让胶囊瞬移归零
  （Pixel 变体踩过，已修）。collect（load 后重定位）走 animate=false，属预期。
- 选中行文字变红：JS 给当前行 li 挂 `.toc-marked`，CSS 置
  `color: var(--toc-marked-color)`（light #d93025 / dark #f28b82，Google Red 系，AA 可读；
  拖拽时颜色跟胶囊实时走）。
- 透明度（v3.4 终态）：default 0.10 / dark 0.12 / pixel 0.35（dark 0.42）/
  **glass 底色完全透明**，仅 1.5px 蓝描边轮廓（light rgba(0,122,255,.6) /
  dark rgba(150,180,255,.55)）+ 选中行红字定位，无 backdrop-filter（模糊会糊字）。
  ⚠️ glass 曾经历 白半透（叠白卡不可见）→ 蓝玻璃调 → 全透明+描边 三轮迭代。
- 皮肤联动：默认=蓝紫半透明圆角胶囊、Pixel=M3 tonal 60% 透明全圆角
  （⚠️ 不透明 tonal 色会完全挡住文字，v3 实测踩过，必须带 alpha）、
  Glass=磨砂白/深雾半透明胶囊；深浅色各有对应值。
- ⚠️ 无头测试环境对「深滚动 + 截图」会渲染空白帧（DOM 探针证实页面状态正常），
  验证此类功能用 scrollTo 拦截 / 数值断言，别拿截图下结论。

## 修改记录（Changelog）

### 2026-12-03 · White v5.1：修复移动端汉堡抽屉打不开（用户真机实测 bug）

- **现象**：手机 White 皮肤点左上角汉堡按钮无任何反应。
- **根因两层**（W43 顶栏化的回归）：
  ① 主题 JS 展开抽屉靠 `#main-menu.show{display:flex}`（id 级 1,1,0），
     被 White 基座 `html[data-style=white] #main-menu{display:none}`（1,1,1）
     更高优先级压制——`.show` 永远展不开；
  ② 即便展开展示，顶栏固定 `height:5.6rem + nowrap` 也会把抽屉压出容器。
- **修复（W53）**：补 `html[data-style=white] #main-menu.show{display:flex}`
  （同元素更高优先级）；移动端 media 内顶栏转 `flex-wrap:wrap + height:auto +
  min-height:5.6rem`，抽屉 `order:5 + flex-basis:100%` 整行排在头像下方，
  汉堡 `margin-left:auto` 靠右。桌面行为零改动。
- **验证陷阱记录**：Edge headless `--window-size=390` 实际 innerWidth=492
  （最小视口限制），截图右侧被缩放裁切造成"按钮消失"假象——排查时用
  probe 读 `window.innerWidth` 与元素 rect，别信窄窗口截图；
  用 500 宽视口复拍抽屉展开态正常（菜单四链 + 风格切换器 + 暗色开关全部可见）。
  探针断言：click 前 display:none → 后 flex、.show 类挂上、menuH=259、
  sidebar 高度自适应 304 ✓。
- 未提交：commit / push 由用户处理。

### 2026-12-03 · White 设为新访客默认皮肤

- **用户拍板**（此前雪儿建议 + 权衡说明：灰阶高亮与仅浅色两个代价已知晓）。
- **改动**：`head/custom.html` 引导脚本两处兜底值 `pixel → white`
  （`s===null` 分支与 catch 分支），注释同步；其余三处（白名单、切换器、
  皮肤 CSS）零改动。老访客已有 localStorage 记忆不受影响；默认只影响
  展示层、不写入 localStorage（显式选择才被记住）。
- **验证**：`_clear.html` 桩清空存储模拟新访客 → 探针 `style=white`、
  hero display=flex、ls=null ✓；首访截图（字标全绘制 + 像素场 + 打字机终态）✓；
  干净构建零警告；临时产物清理。
- 未提交：commit / push 由用户处理。

### 2026-12-03 · White 主题 v4.1：轮播导航按钮移至卡片两侧

- **用户要求**：精选轮的左右按钮从 header 移到卡片区域两边。
- **实现（W52）**：hero 模板新增 `.wh-rail-body`（relative）包裹层，两个
  `.wh-rail-btn` 移入其中 absolute 浮动——prev left:8px / next right:8px、
  top:50% 垂直居中、4rem 方形、白 92% 底 + 发丝描边 + hairline 投影（压在深色
  封面上仍清晰）、disabled 0.35 保留；移动端（<768px）隐藏按钮（手指滑动更自然）。
  header 回归「标题 + 查看全部」两件套。
- ⚠️ 同步清理 W49 的 `.wh-rail-tools/.wh-rail-nav` 死规则并 grep 全项目确认
  零残留（容器结构升级防孤儿选择器纪律）；JS 选择器 `.wh-rail-btn` 不变、
  scrollBy/禁用逻辑原样复用。
- **验证**：探针断言 prev x=8 / next 贴右缘 1056(1104-40-8) / 垂直居中 /
  左端 disabled=true 全过；截图肉眼确认；smooth 滚动在无头下不推进属已知时序，
  代码路径与上轮一致；干净构建零警告；临时产物清理。
- 未提交：commit / push 由用户处理。

### 2026-12-03 · White 主题 v4：切肤擦除转场（theme-split-wipe）+ 字标斜波重绘

- **用户说"继续"**：落地 v3 报告里预留的两个原作彩蛋。
- **W50 切肤擦除转场**（三次取证原作）：机制 = `@property --theme-wipe
  <length-percentage>` 注册 + `::view-transition-old(root)` 挂 100deg
  linear-gradient 遮罩（中央透明带随 --theme-wipe 0→80% 展开），
  0.2s cubic-bezier(.7,0,1,1)；`::view-transition-new(root)` z-index:0 无动画垫底。
  触发在 `footer/custom.html` 切换器 click/键盘（keydown 走 .click() 自动覆盖）：
  `document.startViewTransition(apply)`。
  ⚠️ **两个关键坑**：① view-transition 伪元素树在全局层，**无法按 data-style
  限定作用域**——与原作一致所有皮肤切换都走此转场（已在 white.scss 注明）；
  ② 无头 virtual-time 下转场管线不推进、update 回调被挂起（探针实测
  data-style 不变）——真实浏览器无此问题，但仍加 **150ms 幂等补执行兜底**
  （done 标志防重），保证任何环境状态切换永不丢失；修复后探针
  white→pixel 全链路（dataset/事件/aria-checked/localStorage）通过。
- **W51 字标斜波重绘**：33 个 rect 内联 `--d = x+y`（对角线索引 0-14），
  加载 = 70ms/级正向斜波点亮（总时长 1.44s→0.98s）；hover = 35ms/级重绘；
  移出 = JS 挂 `.is-back`（先摘类+回流重启）反向斜波再点亮一次
  （对应原作 mark-draw-back）；reduced-motion 不挂类。
  W44 旧字标 rect/hover 规则已删（只留 keyframes），防双规则打架。
- **验证**：字标斜波加载完整绘制截图 ✓、--d 33/33 就位 ✓、startViewTransition
  支持 ✓、切换器兜底探针 ✓、pixel 回归 ✓；干净构建零警告；临时产物清理。
- 未提交：commit / push 由用户处理。

### 2026-12-03 · White 主题 v3：像素场背景 + 轮播导航按钮 + 封面加高 + stagger 入场

- **用户反馈四条**：① 精选轮加左右按钮；② 首页背景/文字参考 omarchy 增加持续变化
  动画；③ 文章列表图片显示更多；④ 自主打磨。
- **研究结论**（二次解剖 omarchy）：hero 背景 = `var(--t-field-bg)` + `--t-field-*`
  六档色阶即背景像素调色板；`hero-rise` stagger（90ms/级，
  cubic-bezier(.21,.47,.32,.98)）；watch 区 header 右侧方形按钮组；
  `theme-split-wipe` 为切主题 view-transition（未复刻，见 TODO 候选）。
- **W49 落地**（`white.scss` + `white/hero.html`）：
  - **像素场 canvas**：81 列网格（cell=hero宽/81 夹 7-12px）随机 ~5.5% 星粒，
    三色阶（#9c9c9c/#c3c3c3/#fff）sin 相位呼吸闪烁 + 低频彗星拖尾（暗头亮尾 4px）；
    rAF 带 IO 离屏暂停 + visibilitychange 暂停 + resize 防抖重建 + DPR≤2；
    reduced-motion 只画静态 t=0 帧；hero 底色对齐原作 #e8e8e8。
  - **轮播按钮**：header 右侧「查看全部 → ‹ ›」方形描边按钮组，点击 scrollBy
    一卡宽（卡宽+16），两端自动 disabled（opacity .35），hover 黑描边。
  - **列表封面**：`--article-image-height` 20rem → **30rem**（仅 white 皮肤）。
  - **hero-rise stagger**：`.wh-inner > *` 五级 90ms 步进入场；
    **顶栏滚动态**：scrollY>40 时 `data-scrolled=1` → 底边转 silver + 轻投影
    （原作 nav-past-hero 语言，JS 属性驱动非 class）。
- **验证**：hero 像素场截图（星粒+绘制中字标）、轮播按钮（左端 disabled 正确置灰）、
  封面加高、white×深色兜底像素场共存、pixel 回归零串扰；干净构建零警告；
  临时产物清理。⚠️ 无头 virtual-time 下 CSS animation 时间线不完整推进，
  字标 stagger 截图停在半绘制属时序，真浏览器完整。
- 未提交：commit / push 由用户处理。

### 2026-12-03 · White 主题独立化 v2：顶栏骨架 + hero 像素字标 + 精选轮 + 动效体系

- **用户要求**：把 White 当独立小主题精做，允许改布局、可完全独立重写、先规划后执行、
  不怕慢，并补充"模仿 omarchy 风格，可加入部分动画"。按 7 阶段规划执行。
- **架构拆分**：White 实现从 custom.scss 第 40-42 节整体迁出为独立文件
  `assets/scss/white.scss`（W40-W48），custom.scss 末尾 `@import "white.scss"`；
  新增 `layouts/home.html` overlay 与 `layouts/_partials/white/hero.html`。
- **W43 骨架**：左栏 → sticky 顶栏（毛玻璃 92% + blur + 发丝底边 + 横排菜单 +
  右侧控件区），右栏 → 首页 3 列站点分区网格（#f5f5f5 斜马底出血）/ 文章页 sticky
  TOC 卡；移动端抽屉 omarchy 化；中屏社交图标让位。
  ⚠️ 踩坑：主题 `.menu li a{width:100%}` 让顶栏 li 全部撑成 825px 溢出屏幕，
  且 `#main-menu` 系列是 id 级规则——类级压不过，必须 `html[data-style=white] #main-menu`
  同层级选择器（W43.2/3 修复实录）。
- **W44 hero**：像素字标 HAN（3×5 像素字 SVG，rect 逐个 45ms 延迟绘制 + hover 重绘）、
  tagline chip、打字机标题（65ms/字）+ 1.1s step-end 终端光标、双 CTA；
  精选轮 = helper/image Resource.Resize 640x webp 卡 + 黑渐变题注 + hover 聚焦变暗 +
  pointer 拖拽 + 可反拖进度条（原作 watch rail）。
- **W45/47 动效与质感**：滚动 reveal（IntersectionObserver + 2.6s 强制显形兜底）、
  focus-visible 黑描边、回顶/分页/搜索/归档/links/footer 全页面深度打磨（W46）、
  reduced-motion 与 print 全降级。
- **W48 清扫**：深色态品牌渐变残留（头像上方 ::before 渐变条、accent 描边环）
  高特异性同路径覆盖；搜索框 padding 回退主题结构只换色。
- **⚠️ Sass 坑**：CSS `min(34rem,72vw)` 混单位被 Dart Sass 求值报
  "Incompatible units: 'vw' and 'rem'"，构建直接失败且 --quiet 无输出——
  必须 `#{"min(...)"}` 插值。
- **验证矩阵**：white ×（首页 hero/轮播/站点分区/文章/搜索/归档）+ white×深色兜底 +
  pixel/glass 回归截图全过；探针断言 featured 隐藏、hero display、语法色、
  measure 768px、reveal 时序（3s 后读）、Geist 字体加载（document.fonts.check）；
  干净构建零警告；临时产物清理。
- 未提交：commit / push 由用户处理。

### 2026-12-03 · White 皮肤：omarchy.org white 主题整套复刻（首个允许改布局的皮肤）

- **来源**：用户指定 https://omarchy.org/ 的 `[data-theme=white]`，要求深度学习后
  整套复刻、可切换、允许改布局（区别于以往仅叠加不动结构）。先抓原作 HTML/CSS
  解剖（22 套主题 token 表、0 圆角纪律、body=mono + 标题=Geist、.prose 规格、
  hairline elevation、square 列表符号、silver 选中等），再映射到本站。
- **接入**：切换器第四键 `White`（`footer/custom.html`）+ head 引导白名单 +
  Geist Variable fontsource CDN（仅该皮肤引用，浏览器按需下载）；localStorage
  键与旧机制不变（`colorStyle='white'`）。
- **实现**：`custom.scss` 第 40 节（token + 布局重排 + 组件）、41 节（Mermaid 灰盘）、
  42 节（reduced-motion/打印回退）。要点：
  - 纯灰阶 token 全套 + `--card-border-radius:0` + hairline 环形阴影；
  - **仅浅色**（用户确认跟随原作）：`[data-scheme=dark]` 整套 token 原样重复，
    chroma 深色彩虹语法盘用双属性选择器压回纸面灰阶；
  - body 等宽：第 1 节 body 直写系统栈压过 `--base-font-family`，皮肤内
    `html[data-style=white] body` 同元素覆盖（坑）；
  - 头像直角：圆角真源是 `.sidebar header .site-avatar .site-logo`（(0,3,1) 高特异），
    必须同路径覆盖；
  - measure：原作 48rem=768px，本站 1rem=10px → 写 76.8rem（换算坑）；
  - 目录胶囊变量在 `.toc-slider-widget` 元素级重写（第 39 节元素自身声明压祖先）。
- **验证**：DOM 探针断言（white+light / white+dark / pixel 回归三组）：
  bg=#fff、accent=#6e6e6e、radius=0、bodyFont="JetBrains Mono"、h2=Geist 600、
  p max-width=768px/15px、chroma .k=#000/.s=#383838、blockquote 2px rgb(110,110,110)
  无底、ul=square、切换器 active 黑底直角——全部命中；首页/文章页/代码+Mermaid
  页截图肉眼复核；深色兜底与 pixel 回归截图确认无串扰；干净构建零警告。
  Mermaid 探针 virtual-time 下 svgCount=0 属 JS 时序限制，截图目检灰盘已生效。
- 未提交：commit / push 由用户处理。

### 2026-12-02 · 玻璃胶囊 v3.4：底色全透明

- 用户要求玻璃主题胶囊完全透明方便查看文字：`--toc-marker-bg: transparent`，
  去掉 backdrop-filter（模糊同样会糊字）；仅保留加粗到 1.5px 的蓝描边轮廓
  （light rgba(0,122,255,.6) / dark rgba(150,180,255,.55)）作为抓手标识，
  配合选中行红字定位。其余皮肤不变。
- 验证：glass 顶部截图肉眼确认（描边轮廓 + 红字、文字无遮挡）；构建零警告。
- 未提交：commit / push 由用户处理。

### 2026-12-02 · 目录胶囊 v3.3：修慢一节 + 玻璃色调 + 红字 + 调度兜底

- **慢一节修复**：`activeIdx` 阈值 100→150px（标题进入视口顶部 150px 内即算到达该节，
  与用户"看到标题=在这一节"的直觉对齐；主题 scrollspy 加粗阈值是 20px，胶囊略提前是预期）。
- **调度兜底**：滚动链路 rAF 节流改为 `schedule()`=rAF+64ms setTimeout 双通道先到先执行——
  后台标签页 rAF 挂起时胶囊也能更新；同时暴露了测试环境的真实现：
  **无头 virtual-time 下 scroll 事件与 rAF 都不派发**，验证滚动链路必须
  `scrollTo` + 手动 `dispatchEvent(new Event('scroll'))` 组合，且深滚动截图必空白帧（渲染限制）。
- **玻璃皮肤胶囊**：白半透叠白卡几乎不可见（用户反馈）→ 改 iOS 蓝玻璃调
  （light rgba(0,122,255,.12)+ring .35 / dark rgba(10,132,255,.22)+ring(150,180,255,.3)）。
- **选中行文字改红色**：`--toc-marked-color` light #d93025 / dark #f28b82（Google Red，AA 可读）。
- 验证：探针（scrollTo+手动 dispatch）`aria=9、marked=客户端代码、y=538px` ✓；
  红字 computed rgb(217,48,37) ✓；glass/pixel 顶部截图肉眼确认 ✓；构建零警告。
- 未提交：commit / push 由用户处理。

### 2026-12-02 · 目录胶囊 v3.2：更透 + 选中变色 + 提速

- 底色 alpha 全面下调（default 0.16→0.10、pixel 0.6→0.35、glass 0.55→0.38，
  深色对应下调），胶囊下的文字完全清晰。
- 新增选中行变色：`.toc-marked > a { color: var(--accent-color) }`，
  JS moveTo 同步维护行上的标记类，拖拽时颜色跟胶囊实时走。
- 弹簧时长 0.42s→0.26s、height 0.3s→0.22s，过冲 1.25→1.12，滑动更利落仍带一点弹性。
- 验证：探针确认 `bg=rgba(211,227,253,0.35)`、滚动换行 `marked=客户端代码`（第 9 行）、
  `aColor=rgb(26,115,232)`；Pixel 皮肤截图肉眼确认文字清晰 + 蓝字选中。
- 未提交：commit / push 由用户处理。

### 2026-12-02 · 目录胶囊 v3.1：加高 + 弹簧动效

- 胶囊高度从「行框 -4px、最小 26」改为「行框 +12px、最小 34」，上下各留 6px 包裹感。
- 位移从 `top` 过渡改为 `transform: translateY(var(--toc-y))`（合成器线程更丝滑），
  曲线换成带过冲回弹的弹簧 `cubic-bezier(0.22,1.25,0.36,1)`，duration 0.42s；
  hover 微放大、拖拽时放大 + 投影加深。
- 修复 Pixel 变体 `transform:none` 会抹掉位移变量的复合问题。
- 验证：探针 `h=34px`、computed transform `matrix(1,0,0,1,0,17)`、
  拖到第 9 行 `val=9 scrollY=9042`、`errs=[]`；构建零错误零警告。
- 未提交：commit / push 由用户处理。

### 2026-12-02 · 目录滑块修订（v2）：文字列表回归 + 长方形滑块叠加

- 用户反馈 v1 把目录文字全换成了滑杆，不对。v2 恢复经典目录列表
  （层级、scrollspy 高亮、点条目跳转全部回来），在 widget 右缘叠加
  **长方形滑块**（滚动条 thumb 式：高度随可视/全文比例，最小 22px）。
- 交互不变项：拖拽即时跟手、松手吸附最近小节、键盘 ↑↓/Home/End、`role=slider`。
- 移除 v1 的隐藏 #toc-source、刻度按钮、气泡、当前小节标签；数据源直接用
  可见 `#TableOfContents`。thumb top 加钳制防首尾半截溢出。
- 验证：探针 `listLinks=35`（文字列表回归）、拖到 60% → `scrollY=27668`
  （= 0.6×maxScroll，精确）、`aria-valuenow=60`、thumb 几何正常；
  默认/Pixel 皮肤截图确认「文字 + 右侧长方形滑块」形态。
- 未提交：commit / push 由用户处理。

### 2026-12-02 · 目录改为可拖拽滑块

- 覆盖 `layouts/_partials/widget/toc.html`：经典 TOC 列表改为**竖滑杆**——
  轨道=全文滚动行程、刻度=各标题位置（35 个）、滑块=当前进度；
  数据源是隐藏 `#toc-source`（故意不用 `#TableOfContents` id，
  主题 scrollspy 找不到会安全早退，避免双重监听）。
- 交互（`footer/custom.html` 新增「目录滑块」IIFE）：
  拖拽实时滚动 + 气泡显示目标小节、松手吸附最近小节、点刻度直接跳、
  键盘 ↑↓←→/Home/End 切小节、当前小节名显示在滑杆上方、`role=slider` + aria。
- 两个关键坑（务必保留修法）：
  1. 主题 `html{scroll-behavior:smooth}` 会劫持拖拽跟随 → `jumpRatio` 必须显式
     `behavior:'instant'`（吸附/跳转才用 smooth）；
  2. 拖拽期间 scroll 事件被 `dragging` 抑制 → `endDrag` 里要补一次 `render()`。
- 样式 `custom.scss` 第 39 节：三皮肤联动（默认渐变+iOS 圆钮、Pixel=M3 竖条柄、
  Glass=发光滑块）；tip 初始必须带 `hidden` 属性。
- 验证：`node --check` 5 段脚本全过；无头 Edge 探针实测——拖到 70% 后
  `scrollY=32279、knob=69.9998%、吸附并显示当前小节「ByteBuf分配和管理」`；
  拦截 `scrollTo` 验证刻度点击（tick4→1916）与键盘 End→45761（maxScroll=46113）；
  静态外观截图 × 三皮肤确认。
  ⚠️ 无头环境对「深滚动+截图」渲染空白帧属测试管线限制（DOM 探针证实
  页面状态正常），真实浏览器无此问题，勿误判为 bug。
- 未提交：commit / push 由用户处理。

### 2026-12-02 · 阅读进度条升级（皮肤联动 + 动效）

- DOM 改为「轨道 `.reading-progress-track` > 填充 `.reading-progress-bar`」双层结构
  （`footer/custom.html`），轨道兼做 `role=progressbar` 与 `aria-valuenow` 更新。
- 动效：页顶轨道全隐藏、滚动后淡入（`is-active`）；填充前缘白色引导光点（::after，
  随 width 自然移动）；进行中流光扫过（::before `rp-shine`）；读到底部 `is-done`
  流光熄灭 + 光点脉冲（`rp-pulse`）。reduced-motion 由第 30 节全局规则自动压制。
- 皮肤联动（`custom.scss` 第 17 节重写）：默认=品牌渐变+紫辉光点；
  Pixel=4px 纯色 accent、无流光（M3 扁平）；Glass=轻雾轨道+白色双层辉光。
  打印隐藏选择器已同步改为 track。
- 验证：无头 Edge 滚动探针（40%/100%）× 三皮肤截图确认；`node --check` 4 段脚本全过。
- 未提交：commit / push 由用户处理。

### 2026-12-02 · 皮肤打磨（打印/透明度回退）+ SEO/工程快赢 + 全站巡检

- **A 皮肤打磨**：`custom.scss` 新增第 37 节（打印时皮肤变量强制浅色实底 + 关玻璃特效，
  修复「深色模式打印白底白字」隐患——皮肤选择器优先级高于第 31 节 `:root` 兜底）、
  第 38 节（`prefers-reduced-transparency` 下玻璃风降级实底）；切换器补 radiogroup
  方向键导航（←→↑↓ Home End，选中即切换）。
- **B 快赢**：删 series 死 widget（构建 WARN 清零）；复核「3 篇失效封面」= 0（台账过时）；
  `enableRobotsTXT` + 自定义 `layouts/robots.txt`（内置模板无 Sitemap 行，已补）；
  生成 `static/og-default.png` 并启用 `defaultImage.opengraph`；`.gitignore` 补
  `.DS_Store` 并清理 7 个存量。
- **C 工程**：滚动监听 rAF 节流（见 P2 勾项）；脚本批量补 35 篇 `description`
  （YAML front matter，字节安全插入；审核清单《博客description审核清单.md》在工作区）。
  ⚠️ 教训：批量改 front matter 必须保留闭合分隔符原位，第一版脚本漏 `---` 曾致 35 篇
  构建立败——已用 git 精准恢复后重做；恢复时只动 ` M` 状态文件，不碰用户暂存内容。
- **D 全站巡检**：无头 Edge 截图 6 类页面（首页/分类/搜索/归档/links × Pixel/Glass，
  含归档深色）——两皮肤全页面类型兼容，无皮肤缺陷；发现 2 处内容级裂图
  （用户 WIP 文章 `1连载中/…agentic应用` 引用已删的 `1.png`；远程图床离线渲染失败），
  属内容/网络问题非皮肤问题，留待用户处理。
- 未提交：commit / push 由用户处理。

### 2026-12-02 · 默认 Pixel + 灯箱 FLIP 飞行动效 + Mermaid 自动分色

- **默认风格改 Pixel**：`head/custom.html` 引导脚本语义调整——localStorage 从未存过
  `colorStyle` 的新访客默认 `pixel`；显式选「默认」仍回主题原样；隐私模式异常兜底 pixel。
- **灯箱 FLIP**：开/关过渡动画——大图从被点击缩略图矩形飞行到居中（cubic-bezier .32s），
  关闭反向飞回（未缩放且缩略图可见时）；图片未加载完 onload 后起飞；翻页 `lb-swap` 轻淡入；
  过渡时长与 close 清理计时器（320ms）对齐。
- **Mermaid 自动分色**：第 35 节新增六色循环色盘（流程图节点 `nth-of-type(6n+i)`；
  default=马卡龙、pixel=M3 tonal、glass=统一半透+iOS 发丝描边循环；各配深色版）。
  时序图 actor 因 top/bottom 成对 nth 错位，故意保持单色。
- **验证**：`hugo -D` 构建通过；新访客无 localStorage 截图确认默认 Pixel；
  三皮肤分色截图核验；FLIP 探针实测开/关中间态均为飞行矩阵；内联脚本 `node --check` 全过。
- 未提交：commit / push 由用户处理。

### 2026-12-02 · 双风格皮肤（Pixel / Liquid Glass）+ Mermaid 皮肤联动 + 灯箱 v2

- **需求**：两套可切换的整站风格（谷歌 Pixel、苹果液体玻璃），各自跟随深浅色；
  mermaid 图表皮肤跟随风格；灯箱交互重做（原只能点右上角 × 退出）。
- **风格切换**：`head/custom.html` 内联引导脚本（防闪烁）+
  `footer/custom.html` 的 `.style-switcher`（运行时搬入侧栏底部）+
  `custom.scss` 第 33/34 节两套纯变量皮肤。默认风格保持原样。
- **Mermaid 皮肤**：第 35 节 `--mmd-*` 变量 + `!important` 覆盖 SVG 内联色，
  三风格 × 深浅色六组配色自动联动，零 JS 改动（主题内置机制原样保留）。
- **灯箱 v2**（`footer/custom.html` + `custom.scss` 第 5.1 节重写）：
  滚轮/双击/双指捏合缩放（锚点保持）、拖拽平移（含边界钳制）、
  单击图片或空白/Esc/下划手势退出、左右滑动切图、底部 −/百分比/+ 工具栏、
  打开淡入+缩放动画、遮罩毛玻璃、相邻图片预加载、键盘（←→ +− 0 Esc）。
- **验证**：`hugo -D` 构建通过；无头 Edge 截图矩阵（6 组风格×深浅色 + 三套 mermaid 皮肤）；
  内联脚本 `node --check` 全过；合成事件探针实测「点切换器→data-style 生效→
  灯箱打开→点空白退出」链路通过。
- 未提交：commit / push 由用户处理。

### 2026-12-02 · Mermaid 图表显示功能（改用主题内置方案）

- 续接 11-24 中断的任务。核查发现中断前自建的三件套（`_markup` 自定义钩子 +
  footer ESM 加载器 + `custom.scss` 全套样式）与 **Stack v4.0.3 主题内置 mermaid
  完全重复**：页面同时加载 ESM 与 UMD 两份 `mermaid@11`。
- 对照实验：临时移除自定义三件套后，主题钩子（`pre.mermaid` 隐藏防闪烁）+
  `single.html` 的 `article/components/mermaid` partial 独立渲染成功，且额外提供
  Expand 全屏缩放、加载动画、深浅色双渲染——功能严格占优。
- 最终改动收敛为：删除自定义钩子与 footer 加载脚本；`custom.scss` 第 32 节
  仅保留主题缺失的打印规则（`.mermaid-wrapper` `break-inside: avoid`）。
- 验证：`hugo -D --gc --destination /tmp/mermaid-final` 构建通过；无头 Edge 实测
  测试页两张图渲染为 SVG 且带工具栏；首页等无图页面零脚本泄漏；灯箱/进度条等
  footer 既有功能不受影响。全站 9 篇存量文章（读 Netty in Action、ActorSystem、
  MapReduce 等）的 ```` ```mermaid ```` 围栏即刻生效。
- 清理：删除临时测试草稿 `content/post/_tmp-mermaid-test/` 与误生成的 `package-lock.json`。
- **未提交**：按约定仅修改与验证，commit / push 由用户自行处理。

### 2026-11-24 · 正文图片支持点击放大（自研灯箱）

- 主题自带 PhotoSwipe 只认本地 `gallery-image`，远程图床图片（站内绝大多数）点了没反应。
- 覆盖 `article/components/photoswipe.html`，保留 `gallery.ts` 画廊布局、去掉 CDN 灯箱；
  在 `footer/custom.html` 加轻量灯箱（DOM + 原生 JS）与 `custom.scss` 第 5.1 节样式。
- 所有正文图片统一可点击放大：Esc / 点遮罩关闭、←/→ 翻页、图注与计数、移动端适配。
- 验证：`hugo --quiet -d /tmp/blog-lightbox` 通过；产物中灯箱 DOM/样式/脚本齐备、
  `photoswipe@5` CDN 引用为 0；抽取生成的灯箱脚本经 `node --check` 语法通过。
- **未在真实浏览器中做点击验证**（本地无可用浏览器自动化环境）。

### 2026-11-24 · 文章排版与着色体检（新增 LLM 文章 + 全站表格修复）

- 背景：检查新增的《设计机器学习应用系统》第三部分（LLM）与修改中的「区块链共识简介」，
  顺带全站扫描同类问题。
- **新增文章 `2026-11-24-…-大语言模型/index.md`**：
  - 5 处 `<font color='red'>` → `<span class="text-red">`（废弃标签、深色模式不生效）；
  - 修掉 Goldmark 把 LaTeX 残留解析成斜体的问题（`t*t*` / `s**t*` / `w*w*` → `$t$` / `$s_t$` / `$w$`，
    `O(n2)` / `On` → `$O(n^2)$` / `$O(n)$`）；
  - 裸 GitHub URL → Markdown 外链；`DeCode` 统一为 `Decode`；删除连续空引用块；
  - 错别字约 20 处（应为→因为、额度→的、包换→包含、前置→前馈神经网络、屏率→频率、CUDA变成→编程 等）；
  - 语义着色从 5 处（全 red、约每 1361 字 1 处）补到 18 处（blue 9 / red 6 / green 2 / yellow 1，
    约每 378 字 1 处），与全站「每 400 字 1 处、按语义分色」的规范对齐。
- **「区块链共识简介」**：修复被渲染成裸 `|` 文本的表格（表头/分隔行间夹空行）、
  列表项与后续段落粘连、`mark` 内失效的 `**`；全文「旷工」→「矿工」及「话费→花费、
  犹豫不觉→不决、算计→算力、只能合约→智能合约」等约 12 处错别字。
- **同系列第二部分**：4 处 `<font color>` → `<span class="text-red">`，笔误 `VEA` → `VAE`。
- **全站性修复（重要）**：扫描发现 **36 篇文章共 1079 处表格行间夹空行**，Goldmark 不认，
  全部渲染成裸 `<p>|` 段落（曾达 931 个）。已用精确规则（仅删除「前后均为表格行」的空行、
  跳过 fenced code block）批量清理；全量重建后裸 `<p>|` 归零、`<table>` 增至 683。
- **封面转 WebP**：新增 LLM 文章的 `1.png`（652 KB）→ `1.webp`（68 KB，省 90%），
  front matter 已同步为 `image: 1.webp`；脚本新增 `--min-kb` 参数（默认 700 KB 不变），
  并修掉 `--dry` 会遗留 WebP 产物的问题。
- 验证：`hugo --quiet -d /tmp/blog-webp` 通过；统计全站裸 `<p>|` = 0、`font color` = 0，
  封面引用已指向 WebP。
- **后续写文章注意**：Markdown 表格的**表头 / 分隔行 / 数据行必须紧凑**，任何一行之间夹空行
  都会让整张表退化成裸文本；`<font color>` 一律改用 `.text-*` 语义着色类。

### 2026-11-16 · 同步 fishing-funds v0.3.0（现价看板 + 人民币计价）

- 项目侧 v0.3.0 已发布（4 个提交 + annotated tag，四端 CI 全绿，6 个 release 资产，
  arm64 dmg 的 sha256 与 GitHub digest 比对一致）；按「开源项目文章维护约定」，
  先在项目 `AGENTS.md` §10 写好变更，再回来同步本文。
- `content/post/fishing-funds/index.md`：
  - 新增「v0.3.0 更新：货币模块变成现价看板」整节（四类品种、人民币换算规则、
    内外盘交叉验证表、持有收益率 0% 的修复说明）；
  - 版本信息 v8.7.1-fork.1 → v0.3.0，`lastmod` 更新；
  - 功能一览 / 数据源表 / 代理配置 / 已知边界 / FAQ 全部同步为当前实现
    （新浪为基金默认源、Coincap 已下线、Android 改为签名包 `app-release.apk`）。
- **顺手修掉三个既存渲染坑**（不是本次内容需求，但会破坏页面）：
  - 删掉文首 `[TOC]`（主题自带目录，该标记会原样输出）；
  - 三处 Markdown 表格在表头 / 分隔行 / 数据行之间夹了空行，Goldmark 不认，
    渲染成十几个裸 `<p>| ...` 段落 → 全部改成紧凑表格；
  - `**xxx**：内容` 的紧邻写法在中文语境下右闭合符不成立，新增内容统一加空格。
- 验证：`hugo -d /tmp/blog-build` 本地构建通过；统计成品 HTML 的 `thead`、
  裸 `<p>|`、`[TOC]` 残留数，并与线上页面交叉比对。

### 2026-11-10 · 同步 dmla-mps-lab 项目进展（SFT 完整实跑 + 新工具）

- 项目侧 `stage6_sft_train.py` 已完整跑完 **1,875 步 / 28.1 分钟**，loss **1.860 → 1.647**；
  文章「实测记录」表、原 `hint "warning"`（写的是「完整 SFT 尚未跑完」）已改为实测结论 + `hint "info"`。
- 文章快速开始、八个阶段脚本表补入新增的 `play_sft.py`（交互对话 / 权重对比 / 批量测试工具）。
- `/links/` 页「关于 dmla-mps-lab」段落补上 SFT 实测数字，与文章、项目 README 三处一致。
- 同步更新项目仓库 `README.md` / `GUIDE.md` / `COMPARISON.md` / `AGENTS.md` / `NOTICE.md` 的同一批过时表述，
  并新增 `play_sft.py`；两处仓库均会提交推送。
- **注意**：CUDA 真机仍未实测，文章保留该边界说明，不要连带删掉。

### 2026-11-10 · 补齐 /links/ 页 dmla-mps-lab 的介绍与仓库直链

**背景**：上一轮只给 `/links/` 加了卡片和一行列表，卡片 `website` 指向本站文章，正文没有项目说明、卡片也没有 GitHub 直链；用户指出「这篇文章的相关介绍和链接没有补充到博客开源说明里」。

- `content/page/links/index.md`：
  - 正文新增 `### 关于 dmla-mps-lab`：项目定位、与网页原版的差异、M5 实测（86 分钟 / loss 8.11 → 3.03）、CC BY-NC-SA 4.0 边界，
    以及含 4 条链接的表格（本站介绍文章、GitHub 仓库、DMLA 预训练 / SFT 两章原文）。
  - 「主要项目」列表条目扩写，补 [GitHub 仓库](https://github.com/thecoolboyhan/dmla-mps-lab) 直链。
  - 5 张主要项目卡片均补可选 `repo` 字段（避免只有一张卡片多出一行），`website` 仍指向各自的本站文章。
- `layouts/_partials/article/components/links.html`：支持可选 `$link.repo`，渲染为卡片下方的 `.link-repo` 独立链接；
  **放在外层 `</a>` 之后**以避开嵌套 `<a>`。未设置 `repo` 的卡片输出不变。
- `assets/scss/custom.scss` 第 27 节：新增 `.link-repo` / `.link-repo a`（蓝色加粗、窄屏换行、hover 下划线），
  复用已有 `--c-blue` / `--accent-color-darker`，未新增 CSS 变量。
- 本文件同步：内容规范的 links 字段、目录结构注释、新增「6. links 页卡片双链接」实现说明、本节修改记录。

**验证**：`hugo --destination /tmp/hugo-blog-verify`（本机 v0.166.0 Extended，与 CI 同版本）构建通过，
**315 页 / 792 ms**（仅剩既有 `Widget series not found` WARN）；`/links/index.html` 中 `class="link-repo"` 恰好出现 **5 次**，
分别指向 5 个主要项目仓库，且渲染为 `</a><div class="link-repo"><a ...>`（**无嵌套 `<a>`**）；
正文新增小节、表格与 4 条链接均已渲染；编译后的 `scss/style.min.*.css` 含 3 条 `.link-repo` 规则。
构建输出到 `/tmp`，**未改动 `public/`**。

### 2026-11-10 · 新增 dmla-mps-lab 开源项目文章 + links 卡片

**背景**：新开源仓库 `thecoolboyhan/dmla-mps-lab`（《设计机器学习应用系统》预训练 / SFT 教学降配实验）发布，按「开源项目文章的维护约定」补官网文章与导航卡片。

- 新增 `content/post/dmla-mps-lab/index.md`（page bundle，`slug: dmla-mps-lab` → `/p/dmla-mps-lab/`）：
  内容取自该仓库的 `README.md` / `COMPARISON.md` / `AGENTS.md`，含项目定位、与网页原版的差异、
  平台支持、快速开始、八阶段脚本映射、M5 实测记录、能力边界、许可证与作者介绍。
  **仓库无截图，纯文字**（沿用 `ai-platform` 先例，因此未写 `image:`）。
- `date: 2021-01-01`，沿用既有约定沉到归档底部、不影响自己文章的时间排序；入口靠 `/links/` 页。
- 分类 `开源` / `AI`，tags `开源项目` / `大语言模型` / `PyTorch` / `Apple Silicon` / `LLM`；**未加入「精选」**。
- `content/page/links/index.md`：主要项目卡片 +1，正文「主要项目」列表 +1。
- 本文件同步更新：官网文章列表、文章 ↔ 仓库映射表（四个 → 五个）、本节修改记录。
- 项目侧同步：仓库 `README.md` / `NOTICE.md` 贴上博客地址 <https://thecoolboyhan.github.io> 与作者介绍。

**验证**：`hugo --destination /tmp/hugo-blog-verify`（本机 v0.166.0 Extended，与 CI 同版本）构建通过，
**315 页 / 752 ms**，`/p/dmla-mps-lab/` 与 `/links/` 产物正常；仅剩既有的 `Widget series not found` WARN（P2，见未来计划）。
构建输出到 `/tmp`，**未改动 `public/`**。

> ⚠️ 提交时注意：当时仓库里有用户正在编辑的未提交文章
> （`content/post/2026-11-24-读《设计机器学习应用系统》有感-第三部分大语言模型/index.md`）
> 与多个未跟踪 `.DS_Store`、`package-lock.json`，**只 add 本次涉及的 3 个文件**，不要用 `git add -A`。

### 2026-10-10 · Hello 文章封面改为 Hermes Agent 官网风格的抽象几何封面

**改动**：`content/post/2022-01-01hello-world/`（page bundle，`/p/hello-world/`）

- front matter 由 `image: welcome.jpg` 改为 `image: hello-cover.webp`。
- 新封面为 AI 生成的抽象几何构成画，风格参照 **Hermes Agent 官网**（Nous Research 的开源 AI 智能体，
  <https://hermes-agent.nousresearch.com/>）：深靛蓝底 + 纯电光蓝同心圆环 + 荧光黄 / 纯白线条 + 少量品红，
  瑞士国际主义排版风格，硬边几何、克制留白、中央柔和径向光晕。
- 落地处理：裁掉底部 8% 去除生成工具的「AI 生成」角标（此图底部是纯深色，裁切完全无损）→
  转 WebP（`quality=88`），**2.03 MB PNG → 107 KB WebP**（约 1/19），
  走 Hugo 原生 `imageProcessing` 派生 800/1400 两档 srcset。
- 旧图 `welcome.jpg`（带 VCG 水印的漫画）与从未被引用的 `cover.jpg` **保留**在目录里，不再作为封面。
- 构建验证通过：305 页 / 189 张派生图 / 918 ms；文章页与首页卡片均正确引用新封面，旧图已无引用。

**参考来源（想复刻同类风格时先看这里）**

Hermes Agent 官网的视觉语言可直接从其 CSS 变量读出，不用猜：

| token | 值 | 说明 |
| --- | --- | --- |
| `--hermes-color-blue` | `#0000f2` | **主色**，极高纯度电光蓝，出现 51 次 |
| `--hermes-color-indigo` | `#7900f2` | 紫 |
| `--hermes-color-yellow` | `#f2f200` | 荧光黄，主强调色 |
| `--hermes-color-magenta` | `#f200f2` | 品红 |
| `--hermes-color-neon` | `#79f200` | 荧光绿 |
| `--hermes-color-cyan` | `#00f2f2` | 青 |
| `--hermes-color-orange` | `#f27900` | 橙 |
| `--hermes-color-neutral` | `#616191` | 中性灰紫 |
| 次级蓝 | `#0847c4` / `#ebf5ff` / `#c3ddfd` | 深浅蓝阶 |

字体：`Rules Condensed` / `Rules Extended` / `Rules Gothic Compressed`（压缩展示体）、
`EB Garamond`（衬线）、`Aeonik Fono Pro`（无衬线）、等宽字体。
风格关键词：**瑞士国际主义 + 大字号压缩标题 + 高纯度原色 + 深底高对比**。

> ⚠️ **AI 生成图带角标水印**：生成结果右下角固定有平台水印，直接当封面会很突兀。
> 常规处理是**裁掉底部约 8%**，前提是该区域本就不是构图主体
> （构图主体在上下渐变或地面网格时就安全；若水印压在主体上则需换构图重生成，不要为此做 inpainting）。

> 💡 **生成脚本在本项目不可用**：`buddy-cloud.py image` 用 IDE 会话 JWT 调用会报
> `invalid or expired JWT token`，直接用内置的 `image_gen` 工具即可，不要在脚本上纠结。

### 2026-10-10 · 全站 36 篇精选文章逐篇排版与配色改造

**背景**：在上一条「站点样式体检」之后，进一步逐篇阅读 36 篇精选文章，
按语义补充颜色标记与结构优化。

**新增脚本 `scripts/enhance_posts.py`**（通用、保守、可复现）

- **松散列表合并**：把「列表项是词条 + 说明另起一段」合并为「列表项：说明」。
  站内这类写法极多（无序列表约 3000 条、有序约 1800 条），原先完全靠浏览器默认渲染。
- **标题层级跳级修正**：`h2` 后直接出现 `h4` 时降为 `h3`（只降不升）。
- 带 5 道结构自洽校验，避免误伤：标签配对、加粗配对、说明段落不是列表项、
  不吞并`**词条：**说明` 结构、合并后长度上限。

**内容侧修复（真实bug）**

1. **`<font color='red'>` → `<span class="text-red">`**（79 处 / 15 篇）。
   原写法颜色写死，深色模式下不切换；`text-red` 深浅两套均 ≥4.5:1。
2. **失效的加粗修复**（36 处 / 8 篇）：`**词：**内容` 中 `**` 紧贴文字时整段渲染不出来。
3. **提示框内的 Markdown 未渲染**：`hint.html` / `color.html` 原用 `{{ .Inner }}`，
   直接输出原始文本，导致 **75 个提示框中有 20 个内容是坏的**（`**加粗**` 显示为字面量）。
   改为 `{{ .Inner | .Page.RenderString (dict "display" "block") }}`。
4. **本地绝对路径泄露**：seata篇 9 处 `file:///Users/tom/...`（含用户名）→ 换成 GitHub 链接。
5. **图片 URL 含未编码空格与括号** 1 处 → 线上必然加载失败，已编码。
6. **`[!NOTE]` 是 GitHub 专有语法**，Hugo 不识别会原样显示 → 改为 `hint` shortcode。
7. **表格缺空行导致不渲染**、有序列表编号重复、空列表项、标题内零宽字符、
   重复插图、引用块包裹 shortcode 等，共 218 处（`doc_health`体检脚本产出）。
8. 错别字与术语：`Excutor`、`commitAsyc`、`LOCK_ORNIDARY`、`CLassLoader`、`navtive`、
   `cansel`、`锁卷/炼狱`、`破话枚举单例`、`范逼近定理` 等数十处。

**语义着色**：36 篇逐篇精读，共 **422 处**（红 177 /蓝 109 / 黄 78 / 绿 41 / 灰 17）。
配色语义与四条写法铁律见「2.3 内容排版与配色规范」。

**踩坑记录（重要）**

批量改造用的临时应用器存在缺陷：`{o, c}` 格式的条目没有 `n` 字段，
`nn` 取到空串，**把所有匹配文本替换成了空字符串**，导致一次 git checkout 前的
约 200 处着色与部分正文丢失。发现后已修正为「`n` 为空则跳过」并加断言，
随后从快照回填 + 重新跑通全部批次，最终 422 处全部就位。
**教训：任何批量文本替换都必须有「空结果保护」，且替换后必须统计 before/after 数量。**

**验证**：`hugo --gc --minify` 干净构建通过（69 篇文章页 / 305 页），
全站检查 `加粗失效 0` / `<font> 残留 0` / `空列表项 0` / 异常页 0。

### 2026-10-10 · 全站排版 / 配色 / 可访问性体检并修复

**背景**：对 `custom.scss` 与主题 v4.0.3 的实际编译产物做逐项比对，发现**一批「写了但根本没生效」
的死样式**（长期被误认为生效），以及深色模式配色、中文排版、对比度上的多处实质问题。

**1. 失效的样式（真 bug）**

- **14 处`var(--accent-color, #6a8cff)` 的fallback 从未生效**——主题必定定义了 `--accent-color`
  （浅色 `#34495e` / 深色 `#ecf0f1`），fallback 是死代码。后果：
  深色模式下**每个h1~h6 左侧的3px 竖线、TOC 当前项、正文链接全是近白色**，
  与正文 `rgba(255,255,255,.9)` 几乎无法区分；浅色模式下正文链接是暗灰，辨识度弱。
- **标题锚点样式 20 行全是死代码**：写的是 `.anchor`，主题实际类名是 `a.header-anchor`
  （且用 `position:absolute` 定位，不是 `margin-left`）。
- **表格三个变量全部写错**：`--table-head-background` / `--table-stripe-background` /
  `--table-hover-background` 在主题里都不存在，只靠 `rgba(0,0,0,4%)` fallback 兜住——
  **深色模式下等于没有**，表头无底色、斑马纹不可见（站内 35 篇文章、1253 行表格受影响）。
- `body { line-height: 1.75 }` 无效：`.article-content` 已有 `--article-line-height`(1.85)，优先级更高。
- 行内代码用了不存在的 `--inline-code-color`，绕过了主题的 `--code-text-color`，
  导致**深色模式下玫红字on `#272822` 仅 2.4:1，几乎不可读**。
- `config.toml` 的 `languageCode` 自 0.158.0 起已更名，**每次构建都打 deprecation WARN** → 改为 `locale`。

**2. 额外挖出两个此前没注意到的问题**

- 主题 v4 **完全没有标题字号定制**（只做了左侧竖线 + 锚点）。浏览器默认下
  `h4` 与正文同大、`h5`(0.83em) 反而比正文还小，中文长文里 h3/h4/h5 层级几乎分不出来。
- 主题给 `.article-content pre` 设了 `word-break: break-all`，会让长代码行**硬折行**，
  导致同时设置的 `overflow-x: auto` 永远不触发（横向滚动条根本出不来）。

**3. 已落地的修复**

- **配色令牌化**（`custom.scss` 第 0 节）：强调色统一为浅色 `#4263eb` / 深色 `#a8bcff`
  （均 ≥4.5:1），深浅两套文字色、行内代码色、表格色全部按 **WCAG AA** 重新校准；
  渐变条 / 进度条 / 头像装饰统一走 `--brand-gradient`。
- **中文排版**：`line-break: strict`、`hanging-punctuation`、`text-autospace`（中英文自动间距）、
  `overflow-wrap`（替掉已废弃的 `break-word`）；代码块/表格/提示框/引用块改回 `text-align: left`，
  避免被 `justify` 拉伸。
- **标题阶梯** h1~h6 = 1.9/1.55/1.3/1.12/1/0.95em，竖线宽度随层级递减并同步补偿 padding，
  保证所有标题文字左边界一致；补 `scroll-margin-top` 防止点目录跳转时贴顶。
- **列表**：站内列表极密集（无序 ~3000、有序 ~1800），原先零样式。补缩进、间距、
  `::marker` 强调色、嵌套降权、任务列表对齐。
- **代码块**：覆盖 `word-break`为 `normal` + `white-space: pre`，横向滚动恢复；
  `pre` 补边框（浅色下主题底色 `#fafafa` 与卡片白底区分度不足）。
- **表格**：表头加粗 + 强调色淡底 + 首尾单元格圆角；窄屏（≤700px）整表横向滚动而非把单元格挤成竖排。
- **分隔线**：改为居中渐隐细线（原100px 实心短横）。
- **可访问性**：`:focus-visible` 键盘焦点框、`prefers-reduced-motion: reduce`、
  `@media print`（隐藏侧栏/按钮/评论、展开外链地址、代码块与表格不跨页断裂）。
- **所有 hover 效果包进 `@media (hover: hover)`**：触屏上 `:hover` 会粘住，
  图片点一下就永久保持放大态（此前 `transform: scale(1.01)` 就是如此）。
- **正文外链标识**：`a[href^="http"]::after` 加 SVG mask 图标，站内域名自动排除。

**已验证**：`hugo --gc --minify` 构建通过（305 页），`languageCode` deprecation WARN 已消失，
仅剩原有的 `Widget series not found`（series widget 无数据，属 P2）；
编译产物逐项核对 18 项断言全部 OK；CSS 72.1 KB（+0.5 KB）。
已确认 `data-scheme` 由内联脚本**同步**挂在 `<html>` 上且总是显式设为 `dark`/`light`，
故深色令牌不会污染浅色模式，也不会闪白。

> 📌 **教训**：`var(--主题变量, fallback值)` 这种写法在本项目里**一律是陷阱**——
> fallback 永远不生效，却掩盖了「变量名写错了」这个事实。改样式前先按 2.1 节的命令
> 列出主题真实变量，再动笔。

> 📌 **`custom.scss` 分节编号已整体重排**（现共 31 节，配色令牌集中在第 0 节）。
> 历史变更记录里引用的「第 N 节」是**当时**的编号，仅作历史参考；
> 定位请以**类名 / 选择器**为准，不要按数字找。

### 2026-10-10 · 修复 CI 构建失败：Hugo 版本下限事故

**现象**：2026-10-10 的 P0 优化推送后，CI 全站渲染失败：

```text
Error: failed to render pages: render of "/home/runner/work/.../content/_index.md" failed:
".../hugo-theme-stack/v4@v4.0.3/layouts/baseof.html:2:20":
template: home.html:2:20: executing "home.html" at <.Site.Language.Locale>:
can't evaluate field Locale in type *langs.Language
```

**根因**：上一条记录里的「把 `hugo-version: latest` 锁定为 `HUGO_VERSION`」这一步做错了——

- 锁定时**直接沿用了 starter 遗留的 `0.154.2`**（这个数字本身就是个错误信息：`latest` 时代 CI 实际跑的是 Hugo 0.16x，主题依赖新API），
  并且只在本机（0.166.0）做了验证；
- 主题 v4.0.3 的 `baseof.html:2` 与 `rss.xml:33` 使用 `.Site.Language.Locale`，
  这是 **Hugo 0.158.0 随 `languageCode → locale` 更名一起新增的字段**，0.154.2 的 `langs.Language` 上不存在；
- 于是**每一页**都渲染失败。本地是 0.166.0 所以本地全绿，掩盖了问题。

**修复**：

1. `deploy.yml` 与 `update-theme.yml` 的 `HUGO_VERSION` 由 `0.154.2` → **`0.166.0`**（与本地一致）；
2. `deploy.yml` 的 `Verify installations` 增加**版本下限断言**（`>= 0.158.0`），
   用`sort -V` 比较，不满足直接 `::error::` 退出——以后再把版本调低，会在构建第一步就失败，
   而不是等到渲染阶段才发现全站挂掉；
3. 两个 workflow 均补注释说明该下限的来源（主题模板的 API 依赖）。

**已验证**：

- 断言逻辑：`0.166.0` / `0.158.0` 通过，`0.154.2` / `0.146.0` 被拒；
- `hugo_0.166.0` 的 release 资产存在，且有 `hugo_extended_0.166.0_linux-amd64.tar.gz`（extended 为SCSS 必需）；
- `peaceiris/actions-hugo` **未归档**且 2026-09 仍在维护，此前用 `latest` 能正常下载，说明已适配小写 `linux-amd64` 新命名；
- 本地 `hugo --gc --minify`（0.166.0，与 CI 同版本）构建通过，305 页；
- 两个 workflow 的 YAML 已用 ruby 解析校验通过。

> 📌 **教训**：锁定工具链版本时，**不能沿用历史文档里的版本号**（本项目里`0.154.2` 就是 starter 留下的假信息），
> 必须先确认「该版本 + 当前依赖（本例为主题 v4.0.3）」能否工作；本地验证也要**用与 CI 完全相同的版本**。

### 2026-10-10 · P0 性能与工程可靠性优化

**背景**：全项目排查后按「收益/风险比」选出7 项 P0 并全部落地。核心结果：
**`public/` 293 MB → 18 MB，构建 11 s → 4.8 s，首页 RSS 7.4 MB → 34 KB。**

1. **侧边栏头像 6.6 MB → 45 KB**
   - 根因：主题 `sidebar/left.html` 只调 `helper/image`（**不做任何 Resize**），
     直接把原图 permalink 放进 `<img>`，而原图是 1773×2364 的 6.6 MB PNG，每页首屏都加载。
   - 处理：`assets/img/avatar.png` → 居中裁剪为 400×400 → WebP q82（`assets/img/avatar.webp`），
     `params.toml` 的 `sidebar.avatar` 同步改为 `img/avatar.webp`。
2. **favicon 1.2 MB → 30 KB**：`static/favicon.png` 由 1024×1024 缩到 180×180（路径不变，无需改配置）。
3. **`public/` 293 MB → 18 MB**（两条独立原因）
   - **本地源图 63 MB → 3.9 MB**：
     - 新增 `scripts/optimize_images.py`：保持文件名/格式不变地压缩（缩放 + PNG 8-bit 量化 + JPEG q82），
       **零引用改动**，处理 36 张，60.9 MB → 32.7 MB；
     - 新增 `scripts/cover_to_webp.py`：29 张照片类大封面（书籍封面，量化后仍 1 MB+）→ WebP，
       1 MB → 30~144 KB，并自动同步 front matter 的 `image:`。带三重安全校验（详见「脚本工具」）。
   - **远程图片本地化 139 MB → 0**：主题 `render-image.html` 对**所有**图片（含远程）调用
     `helper/image`，其内部 `resources.GetRemote` 会把外链图床图片下载并**全量发布到 public 根目录**
     （778 个文件 / 139 MB，占 public 的 88%）；同时构建依赖外部图床，实测 gitee / helloimg /
     camo.githubusercontent.com 有 403 与解析失败，**这些图在页面上本来就是坏的**，每次构建刷大量 WARN。
     新增 `layouts/_markup/render-image.html`：远程图片直连原URL，不下载、不生成 srcset。
     本地图片逻辑与主题完全一致（仍带 srcset）。
   - 顺带把 `params.toml` 的 `[imageProcessing.content] widths` 从主题默认 `[800, 1600, 2400]`
     收窄为 `[800, 1400]`。
   - 副作用（正向）：构建不再有远程抓取 WARN，`Processed images` 625 → 187。
4. **RSS 7.4 MB → 34 KB**：`rssFullContent = false`（`params.toml`）+ `[services.rss] limit = 20`（`config.toml`）。
   此前首页 `index.xml` 塞进了全部 75 篇全文（单篇最长 112 KB）。
5. **时区统一**：`config.toml` 新增 `timeZone = "Asia/Shanghai"`，并删除 CI 里的 `TZ: Europe/Oslo`
   （starter 遗留）。此前本地与线上日期渲染依赖构建机时区，可能差一天。
6. **`deploy.yml` 修复**
   - `hugo-version: 'latest'` → `${{ env.HUGO_VERSION }}`（此前版本号形同摆设，构建不可复现）。
     ⚠️ 但这一步当时锁成了 starter 遗留的 `0.154.2`，**锁错了**，导致 CI 全站渲染失败，
     已由上一条记录（2026-10-10 Hugo 版本下限事故）修正为 `0.166.0`；
   - 缓存key 由 `hugo-${{ github.run_id }}`（每次运行都唯一）改为
     `hugo-${{ runner.os }}-${{ hashFiles('go.sum', 'config/**', 'assets/**') }}`。
     原写法导致**缓存内容永不刷新**（save 复用 restore 的旧 primary key）且**每次运行新增一条缓存**，
     会迅速吃满仓库 Actions 缓存配额。
   - 删除无效步骤：`setup-node`、无 `package.json` 的 `npm ci || true`、
     `submodules: recursive`（无 submodule）、`fetch-depth: 0`，以及 `Verify installations` 里的 Node 打印。
7. **`update-theme.yml` 加固**
   - 补`actions/setup-go`（此前 `hugo mod get/tidy` 依赖 runner 镜像预装的 go，版本不可控）；
   - 补 `concurrency`，避免定时任务与手动触发并发写同一分支；
   - 提交前**先完整构建校验**（`hugo --gc --minify --destination /tmp/hugo-verify`），失败则不产生提交；
   - 提交目标从默认分支改为 `ci/update-theme`（`deploy.yml` 只监听 main/master），
     **主题升级不再自动上线**，需人工验证后合并。

> 验证：`hugo --gc --minify` 干净构建通过（305 页 / 11.3 s→4.8 s），仅剩一条既有 WARN
> `Widget series not found`（series widget 无数据，属 P2）。两个 workflow 的 YAML 已用 ruby 解析校验通过。
> 临时文件备份在 `/tmp/hblog-bak/`（原头像与 favicon）。

### 2026-10-09 · 解决 CI渲染超时

- **问题**：GitHub Actions 构建时报 `timed out rendering the page content ... timeout after 1m0s`，
  出错文章为《读〈设计数据密集型应用系统〉（第1版）有感 第二部分》（长文渲染超过默认 60s）。
- **修复**：`config/_default/config.toml` 新增 `timeout = "5m"`（Hugo 渲染超时，含页面内容渲染）。
- 已验证本地 `hugo --quiet` 构建通过；如 CI 仍超时可继续调大。

### 2026-09-22 · 精选框调整

- `layouts/_partials/widget/featured.html`
  - 移除封面图与日期，**仅保留文章标题**。
  - 取数改为 **tags 优先、categories 回退**；`limit` 语义改为 `0`=全部。
- `config/_default/params.toml`：`taxonomy = "tags"`、`term = "精选"`、`limit = 0`。
- `assets/scss/custom.scss`：精选标题字号 `0.85rem → 1rem → 1.6rem`；取消两行截断，改为自动换行。
- **排查结论**：此前精选框只显示 5 篇，原因是 `limit = 5`，**并非取数错误**（全站 35 篇标记了精选）；改为 `limit = 0` 后全部显示。

### 2026-09-22 · 精选框按分类/系列分组

- 需求：把相关的精选文章排到一起（按系列或分类分布）。
- `featured.html`：新增 `groupBy` 参数（`none` / `category` / `series` / `auto`），按分组键输出 `.featured-group` + 组标题。
- `params.toml`：新增 `groupBy = "category"`。
- `custom.scss`：新增 `.featured-group` / `.featured-group-title` 样式。
- **现状数据**：35 篇精选文章中 **0 篇设置了 `series`**；按 `category` 分组得到 16 组（AI / 架构 / 金融 / 其他 / web3 / 分布式事务 / …），其中「其他」组约 10 篇（这些文章只标了 `精选`，没有其他分类）。
- 已验证 `series` / `none` / `auto` 三种模式均可正常构建（`series` 模式因无数据会全部归入「其他」）。

### 2026-09-22 · 精选框头部图标与标题同行

- `featured.html`：把 `.widget-icon` 与 `h2.widget-title` 包进 `.featured-header`（原来图标独占一行）。
- `custom.scss`：新增 `.featured-header` 横排样式（flex + 居中 + `gap: 0.6rem`），并去掉标题自身额外外边距。

### 2026-09-22 · 新增开源项目官网文章 + 重写 links 页

- **新增** `content/post/fishing-funds/index.md`（`slug: fishing-funds` → `/p/fishing-funds/`）：开源项目 Fishing Funds 的官网文章，
  内容来自仓库 README（简介、独立维护背景、功能、数据源、下载/构建、代理、AI 录入、导入导出、配置同步、技术栈、FAQ、许可证、致谢）。
  配图为仓库 `screenshots/` 下的真实截图，已下载到该 page bundle：`banner.png`（封面）、`1.png`（基金）、`2.png`（指数）、`3.png`（板块）。
- **重写** `content/page/links/index.md`：由 Stack 主题示例内容改为「我的开源项目」导航页，
  收录 13 个自有（非 fork）仓库；固定 `slug: links` 保持 `/links/`；Fishing Funds 卡片指向站内官网文章。
  未收录 fork 仓库（TheAlgorithms-Java、hugo-theme-stack-starter、yxip、MoonTV）。
- 新增分类 `开源` / `工具`（未加入 `精选`，如需上精选框可自行添加）。

### 2026-09-22 · 补齐另外三个开源项目官网文章

- **新增** 三篇开源项目官网文章（内容取自各自仓库 README，配图取自仓库内真实图片）：
  - `content/post/type-text-injector/index.md`（`slug: type-text-injector`，Rust + MIT，含 GUI 截图）
  - `content/post/xiaomi-watch-s3-diy/index.md`（`slug: xiaomi-watch-s3-diy`，表盘逆向，含三套表盘预览图）
  - `content/post/ai-platform/index.md`（`slug: ai-platform`，Spring AI + Ollama + JDK 25，仓库无截图，纯文字）
- **更新** `content/page/links/index.md`：「主要项目」四张卡片（Fishing Funds / type-text-injector / xiaomi-watch-s3-diy / ai-platform）的 `website` 改为站内官网文章地址，正文同步补充链接。
- 新增分类 `逆向`（xiaomi 文章）、复用 `AI`（ai-platform 文章）。
- **日期调整**：这 4 篇开源项目官网文章的 `date` 统一改为 `2021-01-01`（早于站内最早文章 2022-03-06），
  使其沉到文章列表/归档最底部，不影响作者自己文章的时间排序；入口靠侧边栏「开源项目」(`/links/`) 页。

### 2026-09-22 · 记录开源项目 AGENTS.md 协作约定

- 前后 4 个开源项目仓库（fishing-funds / type-text-injector / xiaomi-watch-s3-diy / ai-platform）**均已自带 `AGENTS.md`**。
- 需求：后续这些项目若有更新/修改，会记录到各自仓库的 `AGENTS.md`；维护博客文章时应直接读取对应文件。
- 已在本文档**顶部维护约定**与**「开源项目文章的维护约定」小节**中记录：
  维护文章前先读项目仓库的 `AGENTS.md`（配合 README / CHANGELOG），并补充了「文章 ↔ 仓库」映射清单与新增项目的操作步骤。

### 2026-09-22 · links 页卡片显示「项目地址」并强调

- **新增覆盖模板** `layouts/_partials/article/components/links.html`（基于主题同名文件改造）：
  在「标题 + 描述」下方额外渲染 `<span class="link-website">`，内容为 `$link.website`（站内相对链接用 `absURL` 补全），
  站内文章卡片显示完整文章地址、GitHub 卡片显示仓库地址；同时把 `helper/image` 的 `Context` 修正为页面（原主题传的是 link dict）。
- **新增样式** `custom.scss` 第 23 节：`.article-list--compact.links .link-website` 用**强调色 + 加粗**（`var(--accent-color)` / `font-weight:700`），
  hover 变深并加下划线；`.article-details` 加 `min-width:0` 避免长链接撑破卡片。
- 需求来源：让 links 页的项目地址更醒目、便于访客点击。

### 2026-09-22 · links 页正文「本站文章」链接换色加粗

- **问题**：`links` 页正文里的 `[本站文章](/p/xxx/)` 链接仍是默认链接样式（强调色、不加粗），与卡片里已强调的地址不一致。
- **踩坑**：用 `{{< color "blue" >}}[**本站文章**](/p/xxx/){{< /color >}}` 包裹 **不会生效**——
  `{{< >}}` 短代码的 inner 内容不做 Markdown 渲染，链接会原样输出成纯文本。
- **采用方案（纯 Markdown，无需写行内 HTML）**：
  1. 新增覆盖模板 `layouts/_partials/article/components/content.html`，仅当页面有 `links` 参数时给 `.article-content` 加 `has-links` 类；
  2. `custom.scss` 第 24 节：`.article-content.has-links a { font-weight: 700; color: var(--c-blue); }`（hover 变深 + 下划线）。
- 效果：links 页正文的站内链接变成 **深蓝色 + 加粗**；其他文章页完全不受影响（已验证 `has-links` 只出现在 `/links/`）。

## 未来计划 / TODO

> AI 接手时建议优先阅读本节。
>
> 2026-10-10 已完成 P0（性能 + CI 可信度），`public/` 293 MB → 18 MB。
> 以下是排查中发现的 **P1 / P2**，均**尚未处理**，按优先级排列。

### P1 · 内容与 SEO

- [ ] **60 篇文章无 `slug`**：URL 由中文标题生成（percent-encoded，如 `/p/算法-排序/`），
  可读性差、换标题即换 URL。需脚本化补ASCII slug + 同步 `aliases` 保护老URL（改动较大，务必分批）。
- [x] ~~**35 篇文章缺 `description`**~~（2026-12-02 已批量处理）：脚本从正文首个有效段落
  自动摘录 35 篇写入 YAML front matter（审核清单见工作区《博客description审核清单.md》）。
  注意：自动摘录质量参差，建议有空逐篇人工润色。
- [ ] **`精选` 标记与配置错位**：30 篇全在 `categories`，`tags` 中 0 篇；而 `params.toml` 配的是 `taxonomy = "tags"`，
  现在靠 `featured.html` 的回退兜底跑着，删掉回退代码就会静默失效。
- [ ] **categories / tags 语义重叠**：26 vs 68 个词条中有 **15 个重复**（AI / java / mysql / 架构 / 算法 / 信贷核心…），
  同一内容生成两套归档页（已产生 209 个分类/标签 HTML），SEO 重复。建议明确规则：分类=领域大类，tags=主题/技术栈。
- [ ] **两篇 MapReduce 近乎重复**：`content/post/2024-07-15-Powerjob/2024-09-10-MapReduce.md` 与
  `content/post/2025-01-01之前的杂项/2024-09-10-MapReduce.md`（diff 后仅差`hashmap`/`HashMap` 大小写与一个 hint 块）。删一篇 + `aliases`。
- [x] ~~**og:image 全缺**~~（2026-12-02 已处理）：生成 `static/og-default.png`（品牌渐变 1200×630），
  `defaultImage.opengraph` 启用（`enabled = true` + `src = "og-default.png"`）。
- [x] ~~**无 robots.txt**~~（2026-12-02 已处理）：`enableRobotsTXT = true` +
  `layouts/robots.txt` 模板（Hugo 内置模板不含 Sitemap 行，已自定义补上）。
- [x] ~~**3 篇文章的 `image:` 指向不存在的文件**~~（2026-12-02 复核）：全量扫描 78 篇，
  失效本地封面引用为 0，台账过时；构建 WARN 已只剩 series 一项（见下）。
- [x] ~~**`series` 是死配置**~~（2026-12-02 已处理）：删除 homepage 的 series widget，
  构建 `WARN Widget series not found` 清零。

### P2 · 代码质量与一致性

- [x] ~~**死 CSS**~~（2026-10-10 修正判断）：原判定「`@media (prefers-color-scheme: dark)` 永不生效」**不准确**——
  主题内联脚本正常工作时确实总会设置 `data-scheme`，但它位于 `<body>` 首个子节点、
  **属于渲染关键路径**，一旦被 CSP 拦截或 JS 失败，属性就不会存在，此时系统深色偏好仍应生效。
  故该 `@media` 块作为**无 JS 兜底予以保留**，并在 `custom.scss` 与本文「2.1」节写明原因。
- [x] **无障碍**：`prefers-reduced-motion: reduce` 已落地（关闭动画/位移/平滑滚动），
  另补 `:focus-visible` 键盘焦点框与 `@media print` 打印样式。
- [x] **主题一致性**：3 处硬编码 `linear-gradient(90deg, #6a8cff, #9b6cff)` 已抽成 `--brand-gradient`
  （深浅两套），随 `--accent-color` 走；深色模式下的固定黑阴影（`rgba(0,0,0,.08~.18)`）
  改为半透明的 `rgba(15,20,30,…)`，深浅通用。
- [ ] **死配置**：`params.toml` 的 `[imageProcessing.cover]`（主题 0 引用）、`math = false` 但 `markup.toml` 配了 `$$` passthrough
  （写公式会渲染成裸公式）、`config.toml` 的 `disqusShortname`（v3 遗留）、`params.toml` 里约 70 行未使用评论渠道的空字段。
- [ ] **配置隐患**：`config/_default/_languages.toml` 写着 `title = "Example Site"`，一旦被改名为 `languages.toml` 启用多语言会生效。建议删除。
- [x] ~~**JS 性能**~~（2026-12-02 已处理）：`footer/custom.html` 滚动监听改为
  rAF 节流（每帧最多一次）+ `maxScroll` 缓存 + resize 150ms 防抖重测。
- [x] ~~**工程基线（部分）**~~（2026-12-02）：`.gitignore` 已补 `.DS_Store` 并清理存量；
  仍缺 `.editorconfig` / `.gitattributes` / Dependabot，`assets/jsconfig.json` 本机绝对路径未处理。
- [ ] **供应链 / 第三方**：`head/custom.html` 从 jsDelivr 拉 JetBrains Mono，两个 `<link rel=stylesheet>` 是**渲染阻塞**且无 SRI；
  `footer/custom.html:10` 不蒜子用协议相对 URL `//`。
- [ ] **文档失真**：`README.md` 标题仍是 "Hugo Theme Stack Starter Template"，还在教人拉 v3 主题和改 gh-pages 分支；
  `LICENSE` 是主题作者的 MIT，而站点声明 CC BY-NC-SA 4.0（且文章多为公司内部系统设计内容，非商业条款有授权风险）。
- [ ] （后续新增待办请追加到此处）

## CI/CD

- 推送 `main` / `master` 自动触发 `.github/workflows/deploy.yml`：Hugo 构建（`--gc --minify`）→ 上传 artifact → 部署 GitHub Pages。
- `.github/workflows/update-theme.yml` 每日自动更新 Stack 主题，但**推到 `ci/update-theme` 分支、不自动上线**，
  需人工验证后合并（构建校验失败时不会产生提交）。
- CI 环境：**Hugo 0.166.0 Extended**（`HUGO_VERSION` 唯一定义，下限 0.158.0，有断言保护）、
  Dart Sass 1.97.1、Go 1.25.5。**已移除** `TZ: Europe/Oslo`（改由 `config.toml` 的 `timeZone` 控制）、
  Node 24.12.0（无 `package.json`，已删除相关步骤）。
- Hugo 资源缓存 key 由 `hashFiles('go.sum', 'config/**', 'assets/**')` 决定，**不要改回 `github.run_id`**。
- **升级/下调 Hugo 版本前**，务必确认主题 v4.0.3 所需的 API（当前下限 0.158.0），
  并让**本地与 CI 用同一版本**验证——历史上正是「本地 0.166 + CI 0.154」这个错配导致过全站渲染失败。

## 交接提示（Quick Start）

1. 改**样式**：先看 `assets/scss/custom.scss`（有编号分节），注意 `1rem = 10px`。
2. 改**首页 widget**：`config/_default/params.toml` 的 `[[widgets.homepage]]` + `layouts/_partials/widget/*`。
3. 改**布局/短代码**：`layouts/`（覆盖主题同名文件即可）。
4. 改**图片**：先读「4. 图片处理与体积控制」。远程图片不会自动下载，照片类封面请直接用 WebP。
5. 提交前建议执行 `hugo --quiet` 做一次构建校验。
6. 完成后**记得回来更新本文件**（尤其「修改记录」与「未来计划」）。
