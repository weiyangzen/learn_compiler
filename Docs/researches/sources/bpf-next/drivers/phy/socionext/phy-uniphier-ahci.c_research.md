# Research: sources/bpf-next/drivers/phy/socionext/phy-uniphier-ahci.c

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/socionext/phy-uniphier-ahci.c`
- Purpose: AHCI/SATA PHY driver for multiple UniPhier SoCs with legacy Pro4 and newer PXs2/PXs3 flows.
- Important symbols: SoC hooks in `uniphier_ahciphy_soc_data`; per-SoC init/power routines program low-level PLL/TX/RX registers and poll readiness with `readl_poll_timeout()`. Generic PHY ops use `.init/.exit/.power_on/.power_off`.
- Dependencies/config: requires multiple clocks/resets named `"link"`, optional `"phy"`, and for legacy `"gio"`, `"pm"`, `"tx"`, `"rx"`; match table selects `uniphier_pro4_data`, `uniphier_pxs2_data`, or `uniphier_pxs3_data`.
- Integration role: provides the SATA PHY to AHCI controller consumers through `of_phy_simple_xlate`.
- Risks/study notes: `uniphier_ahciphy_pxs3_init()` appears to compute `TXCTRL1`/`RXCTRL` values but never writes them back, unlike nearby code paths; if intentional, hardware may depend only on side effects from reads/dummy delay, otherwise this is a likely bug. Clock/reset unwind paths are carefully staged.
