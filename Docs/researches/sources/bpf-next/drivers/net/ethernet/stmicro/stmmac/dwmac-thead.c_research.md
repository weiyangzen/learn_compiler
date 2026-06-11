# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-thead.c

Source group: `group-002654-6e1b1a7b4bdb`
Grouped report: `Docs/researches/groups/group-002654-6e1b1a7b4bdb_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-thead.c`
- T-HEAD TH1520 glue that drives a separate APB register block for interface mode, TX-clock direction, clock divider, and RX/TX delay controls; key helpers are `thead_dwmac_set_phy_if()`, `thead_dwmac_set_txclk_dir()`, `thead_set_clk_tx_rate()`, and `thead_dwmac_enable_clk()`.
- Integration is straightforward: probe maps the second resource as APB glue space, stores it in `plat->bsp_priv`, and installs `init` plus `set_clk_tx_rate`. Risks/study notes: init hardcodes RX/TX delay fields to zero instead of reading DT tuning; APB clock is treated as optional for old DTs, so speed-change failures can become board-specific.
