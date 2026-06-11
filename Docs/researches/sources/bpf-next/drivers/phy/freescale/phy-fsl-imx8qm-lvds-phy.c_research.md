# Research: sources/bpf-next/drivers/phy/freescale/phy-fsl-imx8qm-lvds-phy.c

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/freescale/phy-fsl-imx8qm-lvds-phy.c`
- Purpose: Dual-channel Mixel LVDS PHY driver for i.MX8QM. It supports master/slave paired channels, LVDS mode validation, clock programming, channel enablement, PLL lock polling, and runtime PM-based power gating.
- Important symbols/configuration: `struct mixel_lvds_phy_priv`, `struct mixel_lvds_phy`, `mixel_lvds_phy_validate()`, `mixel_lvds_phy_configure()`, `mixel_lvds_phy_power_on/off()`, `mixel_lvds_phy_check_slave()`. Key constraints are 7/10 bits-per-lane, 3/4 lanes, and differential clock rate within 25-165 MHz.
- Dependencies/integration: Backed by a parent syscon regmap, one shared reference clock, generic PHY LVDS configure/validate ops, and runtime PM callbacks that toggle `PD` plus init fields.
- Risks/study notes: The driver assumes master configuration is cached before slave validation. Companion-channel coordination is explicit: a master powers the slave when `is_slave` is set on the other instance. Runtime PM reset/init behavior matters because probe performs a POR-like reset through `mixel_lvds_phy_reset()`.
