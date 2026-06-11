# Research: sources/bpf-next/drivers/clk/aspeed/clk-ast2600.c

Source group: `group-001091-462e8c76b963`
Grouped report: `Docs/researches/groups/group-001091-462e8c76b963_research.md`

## `sources/bpf-next/drivers/clk/aspeed/clk-ast2600.c`
AST2600/G6 clock driver with separate early-init and platform-probe phases. It defines a much larger gate table, divisor tables, PLL calculators (`ast2600_calc_pll`, revision-sensitive `ast2600_calc_apll`), custom gate and reset ops for split 32-bit stop/reset registers, early `CLK_OF_DECLARE_DRIVER` setup for core clocks, and a probe path that registers muxes/dividers/gates for peripherals such as eMMC, SDIO, MACs, I3C, video, and UARTs. Dependencies are syscon/regmap, dt-bindings, and the shared Aspeed header. Risks/study notes: behavior depends on silicon revision `soc_rev`; code directly pokes some registers for policy (`d1clk`, I3C source/divider) before registration; like older Aspeed code, it uses global clock tables with deferred placeholders.
