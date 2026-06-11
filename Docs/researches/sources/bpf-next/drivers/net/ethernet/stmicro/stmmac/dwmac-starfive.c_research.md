# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-starfive.c

Source group: `group-002653-3112ab2d559b`
Grouped report: `Docs/researches/groups/group-002653-3112ab2d559b_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-starfive.c`
- Purpose: StarFive glue that writes PHY-interface selection into a syscon-selected field and, for JH7100, programs a fixed GTX clock delay-chain register; it also enables TX/GTX clocks and optionally exposes generic TX-rate switching.
- Integration/risk: depends on `starfive,syscon` phandle args `[offset, shift]`, `tx` and `gtx` clocks, and optional `starfive,tx-use-rgmii-clk`; probe sets `dma_cfg->dche`, `EN_TX_LPI_CLK_PHY_CAP`, and `bsp_priv`. Risk is sparse local validation: only RMII/RGMII are accepted, and the delay-chain programming is a hardcoded SoC constant.
