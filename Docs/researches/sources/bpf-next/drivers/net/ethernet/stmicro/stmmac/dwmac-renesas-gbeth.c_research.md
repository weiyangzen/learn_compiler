# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-renesas-gbeth.c

Source group: `group-002653-3112ab2d559b`
Grouped report: `Docs/researches/groups/group-002653-3112ab2d559b_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-renesas-gbeth.c`
- Purpose: Renesas GBETH/GMAC glue driven by `renesas_gbeth_of_data`; it bulk-enables named clocks, optionally handles reset itself, optionally exposes a PCS from `pcs-handle`, and can delegate TX clock-rate changes to generic stmmac logic.
- Integration/risk: depends on matched clock lists (`tx`, `tx-180`, `rx`, `rx-180` or just `tx`), optional reset line, and optional MIIC PCS node; probe fills `init`/`exit`, `set_clk_tx_rate`, extra stmmac flags, and PCS hooks before `devm_stmmac_pltfr_probe()`. Study note: this file is mostly policy wiring; platform differences are encoded in `of_data`, not per-board conditionals.
