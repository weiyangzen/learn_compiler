# Research: sources/bpf-next/drivers/net/phy/xilinx_gmii2rgmii.c

Source group: `group-002702-ad9400fa6121`
Grouped report: `Docs/researches/groups/group-002702-ad9400fa6121_research.md`

## `sources/bpf-next/drivers/net/phy/xilinx_gmii2rgmii.c`
Purpose: MDIO driver for the Xilinx GMII-to-RGMII converter that wraps an attached PHY and mirrors link speed into the converter register.
Important symbols/config: `struct gmii2rgmii` stores original PHY device/driver, a copied `conv_phy_drv`, and converter MDIO device; `xgmiitorgmii_configure()` programs register `0x10`; probe resolves `phy-handle`, grabs optional clock, clones the underlying PHY driver, and overrides `read_status`/`set_loopback`.
Dependencies/integration: depends on OF `phy-handle`, mdio/phylib, and an existing underlying PHY driver being already bound.
Risks/study notes: this driver mutates `phy_dev->drv` in place and does not show a restore/remove path, so lifetime coupling is delicate; converter register reads/writes ignore error handling; behavior assumes underlying speed reporting remains authoritative.
