# Research: sources/bpf-next/drivers/net/pcs/pcs-mtk-lynxi.c

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/pcs/pcs-mtk-lynxi.c`
**Purpose:** MediaTek LynxI PCS library using MMIO regmap instead of MDIO. **Important symbols/config:** register definitions for SGMII/QPHY blocks; `mtk_pcs_lynxi_config()` handles interface-mode changes, polarity configuration via fwnode properties, link timer, advertisement/BMCR writes, and QPHY power cycling; `pcs_disable` resets remembered interface. **Dependencies/integration:** plugs into phylink, regmap, and PHY polarity helpers; exported create/destroy functions are likely called by MAC/switch drivers. **Risks/study notes:** mode changes intentionally power down/reset the PCS and sleep before clearing QPHY power state; polarity derives from DT/fwnode, so bad firmware data directly changes SerDes inversion.
