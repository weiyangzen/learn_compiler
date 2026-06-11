# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-sun55i.c

Source group: `group-002653-3112ab2d559b`
Grouped report: `Docs/researches/groups/group-002653-3112ab2d559b_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-sun55i.c`
- Purpose: Allwinner sun55i GMAC200 glue that writes a single syscon register to select MII/RGMII/RMII and encode internal TX/RX delays in 100 ps units, then enables MBUS and optional PHY regulator.
- Integration/risk: depends on a `syscon` phandle, optional `tx-internal-delay-ps` / `rx-internal-delay-ps`, `mbus` clock, and optional `phy` regulator; probe also sets `SPH_DISABLE` and `host_dma_width = 32` before `devm_stmmac_pltfr_probe()`. Study note: this is a compact board-configuration driver; the main pitfalls are strict delay formatting and limited interface support.
