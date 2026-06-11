# Research: sources/bpf-next/drivers/clk/aspeed/clk-aspeed.h

Source group: `group-001091-462e8c76b963`
Grouped report: `Docs/researches/groups/group-001091-462e8c76b963_research.md`

## `sources/bpf-next/drivers/clk/aspeed/clk-aspeed.h`
Shared Aspeed clock/reset structures. It defines static gate metadata (`aspeed_gate_data`), runtime gate objects with embedded reset semantics (`aspeed_clk_gate`), reset controller wrapper (`aspeed_reset`), and SoC-specific divisor/PLL callbacks (`aspeed_clk_soc_data`). Integration role is common typing across `clk-aspeed.c` and AST2600 support. Study note: `calc_pll` in `aspeed_clk_soc_data` is the main abstraction point between AST2400 and AST2500 math.
