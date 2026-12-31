# YANGZHI 独立文字博客（Jekyll + GitHub Pages）

这是一个独立于个人网站的文字博客仓库，同时承担两个角色：
1. **独立博客网站**：由 GitHub Pages 自动用 Jekyll 构建上线，采用画片式卡片布局，支持 RSS（`/feed.xml`）。
2. **个人网站主站的数据源**：每次推送自动生成 `/posts.json`，主站（`www.youngyy.me`）实时拉取并按主站自己的「洞察画廊」样式展示，**发文章无需再重新构建和部署主站**。

---

## 日常写作与更新（Obsidian 工作流）

1. 在 **Obsidian** 中选择「打开本地仓库」，直接打开本仓库文件夹（或 `_posts` 文件夹）。
2. 在 `_posts/` 目录下新建 Markdown 文件，按 Jekyll 规范命名：
   ```text
   YYYY-MM-DD-文章短名称.md
   ```
   例如：`2026-12-31-一篇新思考.md`
3. 文件顶部写上 Front Matter：
   ```yaml
   ---
   title: "文章标题"
   date: "2026-12-31"
   posted: "2026-12-31 18:00:00"
   tag: "随笔"
   ---

   正文内容……
   ```
4. 保存后使用 Obsidian 的 **Obsidian Git** 插件一键推送到 GitHub（或手动 `git push`）。
5. 约 **20~40 秒**后：
   - 独立博客自动更新；
   - `posts.json` 自动更新；
   - 刷新你的个人网站 `www.youngyy.me`，新文章自动出现在「洞察画廊」里！

---

## 以后绑定独立域名（如 `blog.youngyy.me`）

1. 在域名 DNS（`youngyy.me` 的解析控制台）新增一条 `CNAME` 记录：
   - 主机记录：`blog`
   - 记录值：`ydy075280-oss.github.io`
2. 在 GitHub 本仓库的 **Settings → Pages → Custom domain** 填入 `blog.youngyy.me` 并勾选 **Enforce HTTPS**。
3. 修改本仓库 `_config.yml` 中的两行：
   ```yaml
   url: "https://blog.youngyy.me"
   baseurl: ""
   ```
4. 把 `personal-website` 中 `src/lib/posts.js` 里的默认 `BLOG_BASE_URL` 改为 `https://blog.youngyy.me`（或设置环境变量 `VITE_BLOG_URL=https://blog.youngyy.me`）即可。
