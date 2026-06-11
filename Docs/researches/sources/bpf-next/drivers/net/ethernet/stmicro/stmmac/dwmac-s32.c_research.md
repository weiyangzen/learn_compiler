# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-s32.c

Source group: `group-002653-3112ab2d559b`
Grouped report: `Docs/researches/groups/group-002653-3112ab2d559b_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-s32.c`
- Purpose: NXP S32G/R glue that prepares dedicated TX/RX interface clocks, chooses per-queue vs shared IRQ mode, and writes a PHY-interface selection register through either syscon or MMIO.
- Integration/risk: depends on `tx`/`rx` clocks, either `nxp,phy-sel` syscon args or a second resource, and queue IRQ resources; probe sets GMAC4 mode, FIFO sizes, `init/exit`, and `set_clk_tx_rate = stmmac_set_clk_tx_rate`. Study note: `s32_gmac_write_phy_intf_select()` currently writes `S32_PHY_INTF_SEL_RGMII` unconditionally while logging the DT mode, so visible code suggests the selector path is effectively hardwired.
