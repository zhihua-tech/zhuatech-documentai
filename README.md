# 知华 DocumentAI 社区版

## 文档批次台账与执行历史

通过正式工作台下达、查询和反馈文档批次。进度取自真实数据；按部门隔离，提交支持回执重放与并发冲突检查。详情关联同部门同编号的核算异常。主管可暂停执行、调整数量与截止日、记录原因并恢复，历史回执保留提交时的进度。升级依次执行 Flyway 至 V4。[操作和回执说明](docs/EXECUTION.md)。

## 文档批次漏页与人工复核负载：异常处理与独立复核

在 [专项核算工作台](docs/REVIEW-DESK.md) 查看结果，选择异常条目登记、修正和提交复核。列明补扫页码和人工复核批号。支持退回重提、逾期筛选和逐版查阅，提交人不能复核自己的记录。执行核算不写库，确认登记后保存选中记录及处置历史。升级需执行 Flyway V2。

2026-10-23 功能更新：**可追溯文档分块**。按 Unicode 码点分块，返回原文起止位置和重叠区间，避免截断代理字符；超出块数上限明确拒绝，不静默丢弃内容。不包含 OCR 或文档二进制解析。 [接口、操作与边界说明](docs/AI_PRACTICAL_UPGRADE_20261023.md)。

[简体中文](README.md) | [English](README.en.md)

> 把合同、发票、证照和业务单据转换为可验证的结构化数据，而不是只有一个“看起来正确”的 OCR 结果。

出品方：[知华科技（上海如静知华信息科技有限公司）](https://www.zhuatech.cn/)　工程包名：`cn.zhuatech.documentai`


## 本次升级：文档批次漏页与人工复核负载

对预期页数、成功页、失败页、重复页及低置信度页进行互斥/包含口径检查，计算未处理页和人工复核工作量。不做OCR或读取原文件。

新增已认证的结构化录入工作台（`/operations.html`），支持批量核算、逐条结果依据、分级复核和CSV/完整JSON导出。结果由真实后端算法计算，不是预置演示数字。所有数值精确传递，不调用外部模型。

**单独执行核算**时：不写库、不审批、不自动执行财务、签署、销毁或设备控制。输入条件满足不是执行授权。[算法、输入边界与接口说明](docs/OPERATIONS-REVIEW.md)。
## 产品现场

![企业文档智能处理中心](docs/images/documentai-admin.png)

平台提供文档分类、OCR、版式分析、字段抽取、签章检测、重复指纹、来源可信校验和人工复核。每个字段均可回到原文页码与位置；置信度不足、必填字段缺失或签章异常时，系统不会自动入库。

| 能力 | 说明 |
| --- | --- |
| 智能接入 | 支持合同、发票、证照、人员资料和自定义单据类型 |
| 可信抽取 | 综合 OCR、版式、来源和字段完整性计算置信度 |
| 质量闭环 | 人工修订、抽样复核、重复检测与准确率看板 |
| 安全设计 | 最小权限、脱敏样本、审计日志与人工最终确认 |

![移动复核工作台](docs/images/documentai-h5.png)

## 开发者快速开始

技术栈：Java 21 / Spring Boot / JWT / JPA / Flyway / MySQL 8；Vue 3 / Vite / Pinia。

```bash
docker compose up --build
```

访问 `http://localhost:5173`，演示账号为 `admin / Demo@2026` 或 `operator / Demo@2026`。文档可信抽取接口：`POST /api/ai/document/extract`。项目同时提供 H2 自动化测试、健康检查和容器化配置；参见 [接口文档](docs/api.md)与[架构说明](docs/architecture.md)。

## 授权声明

本工程仅能用于个人、非商业学习交流，**不得商用**。企业内部部署、生产使用、SaaS、客户交付、收费服务、品牌替换或商业发行，须取得上海如静知华信息科技有限公司书面授权，以 [LICENSE](LICENSE) 为准。

文档智能、OCR/大模型集成、私有化部署、软件项目外包和 FDE 服务，请访问[知华科技官网](https://www.zhuatech.cn/)或添加微信：

| 技术咨询 | 商业授权与定制 |
| --- | --- |
| ![微信咨询一](docs/images/zhuatech-wechat-consulting.png) | ![微信咨询二](docs/images/zhuatech-wechat-consulting-2.png) |

Copyright © 2026 上海如静知华信息科技有限公司

## 企业级文档抽取发布

新增 `POST /api/enterprise/documentai/extraction-release`，覆盖分类、安全、隐私、准确率、关键字段、人工复核、版本和审计，返回 `RELEASE / PILOT / BLOCKED`。详见 [抽取发布说明](docs/ENTERPRISE_EXTRACTION_RELEASE.md)。

## 字段级可信复核

`POST /api/enterprise/documentai/field-review-decision` 对每个抽取字段执行必填、置信度、业务规则和个人信息脱敏校验，并在批次层处理来源哈希、篡改、重复、人工审批和复核职责分离，输出自动入库、人工复核、复核后入库或阻断。详见[字段复核说明](docs/ENTERPRISE_FIELD_REVIEW.md)。

## 文档接入治理门禁

`POST /api/enterprise/documentai/ingestion-governance` 在 OCR 之前校验恶意文件扫描、哈希、可信来源、文件白名单、数据分类、个人信息处理依据、静态加密、重复件和保留期，输出 `ACCEPT / REVIEW / REJECT`，防止不合规文件进入模型和业务库。详见[接入治理说明](docs/ENTERPRISE_INGESTION_GOVERNANCE.md)。

## 输入对照与版本化快照

在既有「文档批次漏页与人工复核负载」基础上，新增 `/comparison.html`：基准与候选两组数据都由当前真实算法重算，按编号展示新增、移除、逐字段变化和精确数值差，支持筛选、分页和全量导出。原核算入口可导出输入快照，对照页经后端完整校验后整体导入；失败不覆盖当前输入。

快照区分项目、字段契约及算法版本。建议较宽松不代表风险已下降，输入摘要不是签名；操作人和时间仅为响应元数据，不是持久化审计。本次未新增模型调用或业务写入，也不代表全系统生产认证。详见[输入对照操作与接口说明](docs/INPUT-COMPARISON.md)。
