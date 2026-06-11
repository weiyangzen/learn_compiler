# Research: sources/bpf-next/drivers/net/ethernet/ti/Kconfig

Source group: `group-002664-3750faa6247f`
Grouped report: `Docs/researches/groups/group-002664-3750faa6247f_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/Kconfig`
- Purpose: top-level Kconfig menu for TI Ethernet drivers and related support blocks.
- Important symbols: vendor gate `NET_VENDOR_TI`; core drivers `TI_DAVINCI_EMAC`, `TI_DAVINCI_MDIO`, `TI_CPSW`, `TI_CPSW_SWITCHDEV`, `TI_CPTS`, `TI_K3_AM65_CPSW_NUSS`, `TI_K3_AM65_CPTS`, `TI_AM65_CPSW_QOS`, plus several Keystone and PRU variants.
- Dependencies/integration: shows which subsystems are selected or implied, especially `PHYLINK`, `PAGE_POOL`, `NET_DEVLINK`, and CPTS/PTP requirements for K3 CPSW; `am65-cpsw-ethtool.c` is relevant when `TI_K3_AM65_CPSW_NUSS` is enabled, with extra behavior gated by `TI_K3_AM65_CPTS` and `TI_AM65_CPSW_QOS`.
- Risks: multiple related symbols alter runtime capability significantly; `TI_CPSW_PHY_SEL` is explicitly deprecated, so any older phy-mode expectations should be treated carefully.
- Study notes: this file is the feature matrix for TI Ethernet; it is the quickest way to understand which optional ethtool/PTP/QoS code paths can compile in.
