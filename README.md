# AI 编译器动手实验

用小张量建立数值参考，练习把模型中的计算拆成可以独立验证的子图。第一份实验从 PyTorch 的逐元素门控开始。

| 实验 | 学什么 | 交付物 |
| --- | --- | --- |
| [01 · 在 GPU 上验证 SiLU-Mul](worksheets/2026-12-07.html) | 张量属性、逐元素乘法、手算与设备核对 | 一张包含代码、推导和实测输出的 HTML 答卷 |

## 开始实验

在 GitHub 文件页点击 **Download raw file** 下载空白 HTML，用本地浏览器打开。讲义和答题区都在文件里。按题意在自己的 Python 环境运行代码，再把代码和实际输出填回去。结束时导出已答副本，可以在另一台电脑上重新打开。

运行 GPU 练习需要可用的 NVIDIA GPU，以及能在该设备上执行运算的 PyTorch。环境配置参考 [PyTorch 安装页](https://pytorch.org/get-started/locally/)。
