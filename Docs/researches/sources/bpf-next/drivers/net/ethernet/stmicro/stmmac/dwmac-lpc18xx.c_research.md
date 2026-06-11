# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-lpc18xx.c

Source group: `group-002653-3112ab2d559b`
Grouped report: `Docs/researches/groups/group-002653-3112ab2d559b_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-lpc18xx.c`
- Purpose: very small LPC18xx/LPC43xx glue driver; only custom behavior is `lpc18xx_set_phy_intf_sel()` writing CREG6 ETHMODE bits for GMII/MII vs RMII.
- Integration/risk: depends on the `nxp,lpc1850-creg` syscon and DT-provided `phy_interface`; probe sets `core_type = DWMAC_CORE_GMAC`, stores the regmap in `bsp_priv`, and hands `set_phy_intf_sel` to the stmmac core. Risk surface is low, but unsupported interfaces fail immediately and there is no local clock/reset logic.
