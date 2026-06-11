# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-sophgo.c

Source group: `group-002653-3112ab2d559b`
Grouped report: `Docs/researches/groups/group-002653-3112ab2d559b_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-sophgo.c`
- Purpose: minimal Sophgo platform glue; SG2044 path only enables the TX clock and selects generic `stmmac_set_clk_tx_rate`, while SG2042 match data additionally rewrites PHY mode through `phy_fix_phy_mode_for_mac_delays()` to account for built-in RX delay.
- Integration/risk: depends on enabled `tx` clock and standard DT parsing; probe mostly adjusts flags (`SPH_DISABLE`, multicast bins) and optionally normalizes PHY mode before calling `stmmac_dvr_probe()`. Risk is that almost all behavior is delegated to core stmmac/PHY helpers, so platform quirks outside internal RX delay are not handled here.
