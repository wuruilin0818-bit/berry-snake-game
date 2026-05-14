# 莓莓贪吃蛇

这是一个纯静态网页小游戏，只要把这个文件夹发布成网站，任何人都可以用自己的电脑打开同一个网址来玩。

## 最简单上线方式

1. 新建一个 GitHub 仓库。
2. 把 `index.html`、`manifest.webmanifest`、`favicon.svg`、`sw.js` 上传到仓库根目录。
3. 打开仓库的 Settings -> Pages。
4. Source 选择 `Deploy from a branch`，分支选 `main`，目录选 `/root`。
5. 保存后等一两分钟，GitHub 会给你一个网站链接。

## 也可以用 Netlify 或 Vercel

把整个文件夹拖到 Netlify Drop，或者导入到 Vercel，都可以直接发布。这个游戏不需要数据库和后端服务器。

## 本地预览

直接打开 `index.html` 就能玩。若想测试安装和离线缓存，请在这个文件夹里启动一个本地网页服务，例如：

```bash
python3 -m http.server 8000
```

然后打开 `http://localhost:8000`。

每个人的最佳分数会保存在各自电脑浏览器里，互不影响。
