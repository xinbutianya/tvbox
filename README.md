# tvbox 配置仓库 · 源清单

> 更新时间：2026-12-10
> 仓库：https://github.com/xinbutianya/tvbox
> 电视/机顶盒请一律使用 `gh-proxy.com` 前缀的地址（电视不认 jsDelivr）

---

## 一、三个常用地址

| 用途 | 地址 |
| --- | --- |
| 电视点播配置（11 站） | `https://gh-proxy.com/https://raw.githubusercontent.com/xinbutianya/tvbox/main/config.json` |
| 桌面点播配置（11 站） | `https://gh-proxy.com/https://raw.githubusercontent.com/xinbutianya/tvbox/main/config-pc.json` |
| 直播源（360 台 6 分组） | `https://gh-proxy.com/https://raw.githubusercontent.com/xinbutianya/tvbox/main/iptv.m3u` |

---

## 二、点播源（电视端 config.json，11 站）

| 名称 | 类型 | 接口 | 老片实测（12 部八九十年代片） |
| --- | --- | --- | --- |
| 非凡资源 | type=1 苹果CMS | http://ffzy.tv/api.php/provide/vod | 12 / 12 |
| 360资源 | type=1 苹果CMS | https://360zy.com/api.php/provide/vod | 10 / 12 |
| 光速资源 | type=1 苹果CMS | https://api.guangsuapi.com/api.php/provide/vod | 6 / 12 |
| 红牛资源 | type=1 苹果CMS | https://www.hongniuzy2.com/api.php/provide/vod | 5 / 12 |
| 虎牙资源 | type=1 苹果CMS | https://www.huyaapi.com/api.php/provide/vod | 5 / 12 |
| 金鹰资源 | type=1 苹果CMS | https://jyzyapi.com/api.php/provide/vod | 5 / 12 |
| 魔都资源 | type=1 苹果CMS | https://www.mdzyapi.com/api.php/provide/vod | 5 / 12 |
| 速播资源 | type=1 苹果CMS | https://subocj.com/api.php/provide/vod | 5 / 12 |
| 闪电资源 | type=1 苹果CMS | https://sdzyapi.com/api.php/provide/vod | 0 / 12 |
| 最大资源 | type=1 苹果CMS | https://api.zuidapi.com/api.php/provide/vod | 0 / 12 |
| 盘搜·网盘 | type=3 csp_PanSou（需 spider.jar） | 免登录网盘分享搜索，默认聚合 so.252035.xyz | 补充型 |

> 老片实测样本：《牧马人》《渴望》《我爱我家》《便衣警察》《编辑部的故事》《围城》《上海滩》《霍元甲》《城南旧事》《芙蓉镇》《三国演义》《西游记》。十站合并后 12 部全部可搜到。
> 已剔除实测搜不到的站（电影天堂、豆瓣、西瓜、黑木耳、魔爪、如意、无极、豪华——多数接口已失效或搜索返回空）。
> 安卓泰捷/OK影视/TVBox 移动版：type=1 就是苹果CMS。桌面版 TVBox 必须写 type=3，否则读不到。

## 三、点播源（桌面端 config-pc.json，11 站，全部 type=3）

无极、闪电、最大、天涯、360、百度、魔都、非凡（多线路）、红牛（多线路）、金鹰（多线路）、建安（多线路）

---

## 四、直播源（iptv.m3u，360 台）

| 分组 | 数量 |
| --- | --- |
| 央视 | 28 |
| 卫视 | 48 |
| 地方台 | 138 |
| 专业频道 | 79 |
| 历届春晚 | 50（齐天乐晚会 1987 西游剧组 1080P + 480P 备用 + 1983–2026） |
| 戏曲春晚 | 17（2011/2012/2015/2017/2018/2019） |

单独拆分的两个列表：

- 历届春晚：`https://gh-proxy.com/https://raw.githubusercontent.com/xinbutianya/tvbox/main/chunwan.m3u`
- 戏曲春晚：`https://gh-proxy.com/https://raw.githubusercontent.com/xinbutianya/tvbox/main/xiqu-chunwan.m3u`

---

## 五、仓库文件说明

| 文件 | 用途 |
| --- | --- |
| config.json | 电视/手机端点播+直播配置（11 站） |
| config-pc.json | 桌面版配置（5 站 type=3，供参考） |
| iptv.m3u | 直播源总表，360 台 6 分组 |
| chunwan.m3u | 历届春晚 48 条 |
| xiqu-chunwan.m3u | 戏曲春晚 17 条 |
| 666.jar | 加固 jar，arm64/x86_64 专用，小米电视（armv7）用不了 |
| spider.jar | catvod 标准未加固 spider，含 PanSou/PanWebShare/PanAli 等网盘类，type=3 站点依赖它 |

---

## 六、改配置时去哪里找

- **电视端**：TVBox → 设置 → 配置地址（点播/直播两栏）→ 填上面第一节的地址
  换完要在 设置 → 清空缓存 再重启，否则读的还是旧列表。
- **桌面端**：`%AppData%\tvbox-desktop\presets\gitee-config-fixed.json`
  改 `lives[0].url` 即可，改前先备份。
- **源全部失效时**：改这里的 m3u/json 并重新上传，地址不变，客户端不用动。

---

## 七、已知限制

- 电视（VIDAA / Android 4.4.2）不通 jsDelivr，必须走 gh-proxy。
- 电视无 root，TVBox 私有配置改不了，只能通过 UI 的配置地址输入框。
- 直播里的本地台是 `192.168.3.241:12123` 转发的联通组播，依赖那台设备在线。
- 春晚源多为快手 CDN 直链，属第三方搬运，随时可能下架。