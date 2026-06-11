# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/emac/Makefile

Source group: `group-002628-ed28241e9a5a`
Grouped report: `Docs/researches/groups/group-002628-ed28241e9a5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/emac/Makefile`
- Purpose: Kbuild manifest for the Qualcomm EMAC driver.
- Important symbols/config: `obj-$(CONFIG_QCOM_EMAC) += qcom-emac.o` and the object list `qcom-emac-objs := emac.o emac-mac.o emac-phy.o emac-sgmii.o emac-ethtool.o emac-sgmii-fsm9900.o emac-sgmii-qdf2432.o emac-sgmii-qdf2400.o`.
- Dependencies: ties the core driver, MAC/PHY layers, ethtool support, and SoC-specific SGMII implementations into one module/built-in object.
- Integration role: shows the internal split of the EMAC driver and where the files in this manifest sit within that composition.
- Risks: platform-specific SGMII support is statically linked into the same driver object, so probe-time discrimination must happen in source not here.
- Study notes: useful roadmap file for navigating the EMAC implementation: `emac-mac.*` is data path, `emac-phy.*` is MDIO/PHY hookup, `emac-ethtool.c` is management surface.
