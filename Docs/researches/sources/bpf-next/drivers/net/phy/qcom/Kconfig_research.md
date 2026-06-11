# Research: sources/bpf-next/drivers/net/phy/qcom/Kconfig

Source group: `group-002701-099c40b489b5`
Grouped report: `Docs/researches/groups/group-002701-099c40b489b5_research.md`

## `sources/bpf-next/drivers/net/phy/qcom/Kconfig`
- Purpose: build-time configuration for Qualcomm PHY drivers.
- Important symbols: `QCOM_NET_PHYLIB` is a shared library switch; `AT803X_PHY`, `QCA83XX_PHY`, `QCA808X_PHY`, `QCA807X_PHY` select individual drivers.
- Configuration details: `AT803X_PHY` depends on `REGULATOR`; `QCA807X_PHY` depends on `OF_MDIO` and selects `PHY_PACKAGE`; all leaf drivers select `QCOM_NET_PHYLIB`.
- Dependencies/integration: ties each driver object to Kconfig and ensures common helper code is built whenever a Qualcomm PHY driver is enabled.
- Risks: `QCOM_NET_PHYLIB` has no prompt and is effectively internal; missing dependency symbols will silently hide drivers from configs.
- Study notes: this file explains why the common library exists as a separate object and why QCA807x is the only one that hard-requires PHY package support.
