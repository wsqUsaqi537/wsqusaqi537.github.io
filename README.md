# 英文学术风个人网站使用说明

这是供你自行上传到 GitHub Pages 的网站源码。网站包含个人资料与经历、项目、博客三个板块，页面正文为英文。

源简历只有占位内容，因此本网站没有填写任何真实姓名、学校、项目或成果。请先替换英文占位内容，再正式对外分享。源 Word 文件未包含在网站里，也未被修改。

## 先修改这三处

1. `_data/profile.yml`：填写姓名、研究兴趣、教育和经历，联系方式可以暂时留空。
2. `index.md`：填写英文个人简介；`_config.yml`：填写网页简介。网站标题可留空，自动使用你的姓名，也可以单独设置。
3. `_projects/` 和 `_posts/`：把示例项目、示例文章换成你的内容，或者先删除。没有项目或文章时，页面会显示简短的空状态提示。

不需要改布局或安装软件，就可以完成这些更新。上传后也能直接在 GitHub 网页中编辑相应文件，每次保存后等待网站重新发布即可。

## 一、首次发布

### 1. 解压网站压缩包

解压 `academic-personal-site.zip`。需要上传的是解压后里面的文件和文件夹，不是 ZIP 压缩包本身，也不是最外层文件夹。

网站源码包括：

```text
_config.yml                 网站设置
_data/profile.yml           姓名、联系方式、教育、经历、技能
_layouts/                   页面布局，通常不需要修改
_projects/sample-project.md 项目示例，可替换或复制
_posts/2026-10-23-a-first-note.md  博客示例，可替换或删除
assets/                     样式和图标，也可放照片和图片
blog/index.html             博客目录
projects/index.html         项目目录
index.md                    首页个人简介
404.html                    页面不存在时的提示
Gemfile                     可选的本地构建依赖
README.md                   本说明
```

### 2. 创建 GitHub 仓库

登录 GitHub，选择右上角 **+ → New repository**：

- Repository name：填 `你的GitHub用户名.github.io`，将用户名换成你实际的账号名并使用小写。例如账号为 `alexchen`，仓库名就是 `alexchen.github.io`。
- Visibility：选择 **Public**。GitHub Free 账户使用公开仓库发布 Pages。
- 开启 **Add README**，以便先建立默认分支。
- 点击 **Create repository**。

如果同名仓库已经存在，请先检查原有内容，不要直接覆盖旧网站。

### 3. 上传源码

打开仓库的 **Code → Add file → Upload files**，把解压后的所有文件和文件夹拖入上传区域，保留目录层级。

上传结果中，`index.md`、`_config.yml` 和 `_data` 应直接出现在仓库根目录，而不是藏在另一个 `academic-personal-site` 文件夹里。所有下划线开头的文件夹都必须上传。

页面下方填中文提交说明，例如“添加个人网站”，然后点击 **Commit changes**。仓库原有的 README 会被本说明替换；如果你要保留原 README，请先备份。

不要上传源 Word 简历、网站 ZIP 或临时预览文件。

### 4. 启用 GitHub Pages

进入仓库 **Settings → Pages → Build and deployment**：

- Source：**Deploy from a branch**。
- Branch：选你刚才上传文件的分支，新仓库通常为 **main**。
- Folder：**/ (root)**。
- 点击 **Save**。

本模板使用 GitHub Pages 原生支持的 Jekyll，不需要另外配置构建工作流，也不需要安装任何本地软件。不要添加 `.nojekyll`，否则 Markdown 和页面模板不会正常生成。

发布可能需要约 10 分钟。可以在仓库的 **Actions** 标签查看 `pages build and deployment` 的运行结果，然后回到 **Settings → Pages → Visit site** 打开正式网站。

最终地址为 `https://你的GitHub用户名.github.io/`。你的电脑关机后，网站仍可访问。

### 5. 发布后检查

打开首页、Projects、Blog，点击项目和文章标题检查详情页；再用手机打开一次。确认自己的真实资料已经替换占位内容，图片和链接也能正常打开。

## 二、填写个人资料与经历

### 首页简介

编辑 `index.md`：保留顶部两行 `---` 之间的设置，在第二行 `---` 后填写英文简介。支持普通 Markdown。

### 教育、实习、科研相关经历与技能

编辑 `_data/profile.yml`：

- `name`：英文名或姓名拼音。
- `initials`：头像位置显示的姓名缩写。
- `headline`：专业或研究方向。
- `department`、`institution`、`location`：院系、学校或机构、城市。
- `interests`：研究兴趣列表。
- `education`：教育经历，可以复制一个条目增加经历。
- `experience`：实习、工作、实验室或其他经历。
- `skills`：技能与语言。
- `achievements`：成果与荣誉，目前为空，网站会自动隐藏该部分。

可选联系信息默认留空，填写后才显示链接：

```yaml
email: "你的公开联系邮箱"
github: "https://github.com/你的用户名"
scholar: "你的完整Google Scholar个人主页链接"
cv: "/assets/cv.pdf"
photo: "/assets/portrait.jpg"
```

如果启用 `photo` 或 `cv`，请把相应文件上传到 `assets/`。这两个链接必须与文件名完全一致，注意大小写。

添加荣誉的格式如下，用这段替换 `achievements: []`：

```yaml
achievements:
  - title: "Award name"
    year: "2026"
    details: "Awarding institution and level."
```

不需要某个部分时，可以把它设为空列表，例如 `skills: []`、`experience: []`。页面会自动隐藏这个部分。

YAML 的缩进使用空格，不要使用 Tab。文本建议保留在双引号内；如果文本内要写双引号，请用 `\"` 转义，或使用英文单引号包裹整段。

`_config.yml` 中的 `title` 是浏览器标签页标题：留空会自动使用 `_data/profile.yml` 中的姓名；也可以填写其他标题。`description` 是首页使用的简短英文介绍，填写后会写入网页简介信息。

## 三、添加项目

在 `_projects/` 中复制 `sample-project.md`，改名为简短的英文文件名，例如 `my-research-project.md`。一个 Markdown 文件对应一个项目详情页。

顶部设置示例：

```yaml
---
title: "Project title"
kind: "Research project"
period: "2025 — 2026"
role: "Your role"
order: 1
summary: "A short description of the question and your contribution."
tags: ["Topic", "Method"]
repository: ""
paper: ""
demo: ""
---
```

第二条 `---` 后写项目正文。建议保留研究问题、个人贡献、成果、反思这些内容，但可以自行调整小标题。`order` 越小，项目在目录中越靠前。`repository`、`paper`、`demo` 填完整网址；留空时不会显示链接。

删除不需要的项目示例后，目录也会自动更新。

## 四、发布博客

在 GitHub 仓库中选择 **Add file → Create new file**，文件名填写：

```text
_posts/YYYY-MM-DD-your-post-title.md
```

例如 `_posts/2026-10-23-reading-notes.md`。请使用实际发布日期，不要把日期设在未来：未来文章默认不显示。每篇文章使用不同文件名。

文件内容格式：

```markdown
---
title: "Reading notes"
date: 2026-10-23
description: "A short introduction to this entry."
tags: ["Reading", "Research"]
---

Write your opening paragraph here.

## A section heading

Continue your note here. You can use **bold**, *italics*, lists, and links.
```

日期与文件名中的日期保持一致，并换成你实际的发布日期。只写日期时使用当天零点，避免复制示例中的具体时间后，文章因尚未到点而暂时不显示。网站时区为 `Asia/Shanghai`。标题可使用英文或中文；整站导航默认为英文，但文章内容可以使用任何语言。

点击 **Commit changes** 后等待 GitHub 发布，文章会自动出现在 Blog 列表中，按时间倒序排列。示例文章可直接删除，也可以改成你自己的第一篇文章，并删除顶部的 `sample: true` 和正文示例提示。

### 添加文章图片

将图片上传到 `assets/`，在文章中使用：

```markdown
![A description of the image]({{ '/assets/your-image.jpg' | relative_url }})
```

这种写法兼容个人主页和带仓库路径的项目网站。上传大图前建议先压缩。

## 五、修改外观

编辑 `assets/style.css` 顶部的颜色变量即可调整主题。字体使用设备自带字体，不依赖 Google Fonts 或其他外部字体服务。页面支持手机、自适应排版、键盘导航与打印。

修改 `assets/favicon.svg` 可以更换浏览器标签页图标。

## 六、常见问题

**首页出现项目文件列表或 README，而不是设计好的页面**

先确认 Pages 发布目录是正确分支的 `/ (root)`，并且 `index.md` 和 `_layouts/` 位于仓库根目录；确认没有 `.nojekyll` 文件，再查看 Actions 构建是否成功。

**页面能打开，但样式或跳转出错**

如果仓库是 `用户名.github.io`，`_config.yml` 中 `baseurl` 保持 `""`。如果使用普通项目仓库，例如仓库名 `personal-site`，请把 `baseurl` 改为 `"/personal-site"`，地址相应为 `https://用户名.github.io/personal-site/`。路径区分大小写。

**博客没有出现**

确认文件位于 `_posts/`、文件名格式正确、文件有顶部 `---` 设置区、日期不在未来，以及 Actions 构建成功。仓库改动不会立刻出现在网页上，需要等待发布。

**能否直接双击 index.md 预览？**

不能直接预览完整网站；这是需要 Jekyll 生成的源码。首次使用只需按上面步骤上传 GitHub。若你以后要本地开发，需要安装兼容 Jekyll 3.10 的 Ruby 与 Bundler，在网站目录执行 `bundle install`、`bundle exec jekyll serve`，再访问命令给出的地址。这不是在线发布的必需步骤。

**能否绑定自己的域名？**

可以。以后购买域名，在 Pages 的 **Custom domain** 设置，并按 GitHub 官方文档配置 DNS。先完成现有 GitHub 地址的发布，再绑定域名即可。

## 官方参考

- GitHub Pages 快速开始：https://docs.github.com/en/pages/quickstart
- 分支发布设置：https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- GitHub Pages 与 Jekyll：https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/about-github-pages-and-jekyll
- 自定义域名：https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site
