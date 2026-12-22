# 糖豆 Tangdou

<!-- series:head 由 syydaniel/skills 生成，请到那边改 -->
<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/syydaniel/syydaniel/main/assets/banner/tangdou-dark.svg"><img src="https://raw.githubusercontent.com/syydaniel/syydaniel/main/assets/banner/tangdou-light.svg" width="100%" alt="糖豆：养在 Mac 桌面上的一家果蝇"></picture>
<!-- /series:head -->

糖豆是一只养在 Mac 桌面上的果蝇，平时沿着窗口边上散步。鼠标凑过去它会躲，你打字、天黑、电脑发烫，它也会有反应。

底子是 Denis Shiryaev 的 [DesktopFly](https://github.com/DenisSergeevitch/desktop-fly)：科学家把真实果蝇的神经元一个个连成了图，他拿其中一小部分来控制这只果蝇怎么动。我在上面加了喂食、找伴侣和生小果蝇，还有一个陪我读文献的模式。

![糖豆](assets/fly.png)

## 养它

从菜单栏的 🪰 打开照料面板。

- **喂糖水。** 点「喂一滴糖水」，食物旁边会有一个橙色的圈。糖豆走过去，花 5 秒吃完，中途吓到了会先跑掉。饿的时候桌面上也会自己冒出糖水或者花，它会走过去吃。
- **找不到它了**就点「找到糖豆」，它身边会亮一个薄荷色的圈，亮 6 秒。
- **一家子。** 先「找个伴侣」，再点「模拟繁育」。从卵到幼虫、蛹，再到飞出来一只新的，两分钟多一点。连糖豆自己在内，最多三只。
- **看它的脑子。** 可以打开神经活动的窗口，点一块区域刺激一下试试。
- **科研模式。** 点「同步 Zotero」，它就开始读你电脑上 Zotero 里的文献，每 45 秒一篇，也可以点「读下一篇」催它。读一篇摘要加 20 分，读到 PDF 全文再加 80 分，一百分升一级，从「实验室新生」开始。只在本机读，文献不会传出去。要先装一个叫 `zot` 的小工具：`uv tool install pyzotero-cli`。

关掉以后，它吃得饱不饱、家里有几只，下次打开就不记得了，这个还没有做。

## 装上

要 macOS 13 以上和 Xcode 命令行工具：

```bash
git clone https://github.com/syydaniel/tangdou.git
cd tangdou
./package.sh
```

然后在 Finder 里打开 `dist/Tangdou.app`。[Releases](../../releases) 里有几个早期打好的包，科研模式在别人的电脑上用不了，还是自己编译的好。最低写的是 macOS 13，这个是跟着原项目来的，旧系统我没有试过。`windows/` 那个文件夹是原项目的 Windows 版，我没有动。

不想打包的话 `./build.sh` 再 `./DesktopFly` 也能跑。改完代码可以跑一遍自检：

```bash
./DesktopFly --caretest
./DesktopFly --familytest
./DesktopFly --simtest
./DesktopFly --behaviortest
./DesktopFly --locomotortest
```

## 哪些是真的，哪些是游戏

只有主果蝇用了神经回路，668 个 FlyWire 的神经元加上 1045 个 MaleCNS 的。伴侣和小果蝇是照着写好的规则动的。吃东西、求偶、繁育都是我加的游戏，那套回路并没有学会这些。详细的来源和边界写在 [UPSTREAM.md](UPSTREAM.md)。

它只知道你在打字，不知道打的是什么。不联网，也不截屏。

## 许可

代码是 MIT，保留了原作者 Denis Shiryaev 的版权。数据要分开看：FlyWire 那份是 CC BY-NC 4.0，不能商用；MaleCNS 那份是 CC BY 4.0。见 [LICENSE](LICENSE) 和 [data/DATA_LICENSE.md](data/DATA_LICENSE.md)。

<sub>In English: a small family of fruit flies that lives on your Mac desktop, forked from DesktopFly. The main fly is driven by a circuit model built from real connectome data. Feeding and breeding are game rules I added on top.</sub>
