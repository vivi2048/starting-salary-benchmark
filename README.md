<div align="center">
  <h2>💰 应届生起薪基准 · 2027 届</h2>
  <p>基于税前薪资数据的应届生起薪基准速查工具</p>
</div>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-indigo" alt="version">
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="license">
  <img src="https://img.shields.io/badge/frontend-pure--html-green" alt="frontend">
  <img src="https://img.shields.io/badge/offline-ready-teal" alt="offline">
</p>

按专业、院校、学历、城市、单位性质、实习经历、岗位方向，实时核算 2027 届应届生税前月薪参考值。单文件、纯前端，朱红印章风格的工资条视觉，填单即算，支持学历自动修正与中文大写金额。

**业务流程**

```text
专业 × 院校 × 学历 × 城市 → 城市基准
  + 单位性质 + 实习经历 + 岗位方向 → 税前月薪
```

---

## 功能

|          |                                        |
|----------|----------------------------------------|
| 起薪核算 | 7 维度选择（专业 / 院校 / 学历 / 城市 / 单位 / 实习 / 岗位），实时计算税前月薪 |
| 城市基准 | 按专业 × 院校 × 学历，在城市档位下查表得到基准值 |
| 溢价明细 | 单位性质、实习经历、岗位方向对应的加减项逐项展示 |
| 学历修正 | 专科院校按专科计薪，非专科院校不设专科、按本科计薪 |
| 大写金额 | 自动生成人民币中文大写金额 |
| 工资条视觉 | 朱红印章风格工资条，支持打印 / 存 PDF |

## 技术栈

| 层 | 技术 |
| --- | --- |
| 页面 | 单文件 HTML + 内联 CSS / JavaScript，无外部依赖 |
| 数据 | 内联查表数据与加减项规则 |
| 运行 | 本机系统字体，离线可用，不发起外部请求 |

## 快速开始

无需安装、无需构建，直接双击打开 `starting-salary-benchmark.html` 即可；也可以先克隆仓库：

### 1. 克隆项目

```bash
git clone https://github.com/vivi2048/starting-salary-benchmark.git
cd starting-salary-benchmark
```

### 2. 打开页面

用浏览器打开 `starting-salary-benchmark.html`。页面只使用本机系统字体与内联样式，不发起任何外部请求，离线可用；点击「打印 / 存 PDF」可输出纸质工资条样式。

## 计算口径

```text
税前月薪 = 城市基准 + 单位性质 + 实习经历 + 岗位方向
```

| 维度 | 说明 |
| --- | --- |
| 城市基准 | 按专业 × 院校 × 学历，在城市档位下查表得到的基准值 |
| 单位性质 | 外企、央企、银行、国企、私企、事业编、考公等对应的加减项 |
| 实习经历 | 实习次数对应的溢价 |
| 岗位方向 | 技术研发、数据 / 产品、市场销售、行政文职等对应的加减项 |

其中「学历」与「院校」存在自动修正：专科院校按专科计薪，非专科院校不设专科学历、按本科计薪。

## 项目结构

```text
starting-salary-benchmark/
├── starting-salary-benchmark.html  # 单文件页面，样式、数据与脚本内联
├── README.md
└── LICENSE
```

## 数据说明

- 数据基于 2027 届校招基准样本估算，仅供参考，不构成任何机构出具的凭证。
- 实际薪资受行业、公司规模、个人能力等多重因素影响。
- 数值均指税前月薪（人民币）。

## 许可证

[MIT License](LICENSE)
