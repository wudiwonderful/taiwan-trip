# 台湾旅行人格车票

根据 MBTI 和出发城市推荐台湾旅行路线的网站，结果页用 OpenStreetMap 地图显示路线。

## 上线步骤（GitHub + Vercel，免费）

1. 注册 GitHub 账号：https://github.com
2. 新建一个仓库（New repository），名字比如 `taiwan-trip`，选 Public。
3. 在仓库页面点 “Add file” → “Upload files”，把 `index.html` 和这个 `README.md` 拖进去，点 “Commit changes”。
4. 用 GitHub 账号登录 Vercel：https://vercel.com
5. 在 Vercel 点 “Add New…” → “Project”，选刚才的 `taiwan-trip` 仓库，点 “Deploy”。不用改任何设置。
6. 等一分钟左右，Vercel 会给你一个 `xxx.vercel.app` 的网址，这就是你的网站。

以后要改网站，只要在 GitHub 上重新上传 `index.html`，Vercel 会自动更新。

## 现在用到的外部服务

- 地图：Leaflet 1.9.4 + OpenStreetMap 地图图块，免费，不用申请密钥。页面右下角必须保留 “© OpenStreetMap contributors” 的署名。流量变大以后要换成付费图块服务，OpenStreetMap 官方图块不适合大量使用。
- 字体：Google Fonts（Noto Sans SC）。

## Google 地图密钥（地址补全 + 路程时间）

密钥放在 `config.js` 里。在 GitHub 上打开 config.js，点铅笔图标编辑，把密钥粘贴到单引号中间，点 “Commit changes”，Vercel 会自动更新。
密钥一定要在 Google Cloud 控制台里限制成只有你的网址（比如 `taiwan-trip-delta.vercel.app/*`）能用。

## 之后可以加的

- TDX 公共交通数据（台铁、公车、YouBike）：需要注册 TDX 会员并拿到 Client Id / Client Secret。Secret 不能写在 index.html 里，要放在 Vercel 的环境变量里，通过 `api/` 文件夹里的后端函数调用。

## 注意

- 路线和景点坐标是示例内容，坐标是大致位置，正式使用前请逐个核对。
- 大陆网络打开 vercel.app 和 OpenStreetMap 可能很慢或打不开。
