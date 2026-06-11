# Research: sources/bpf-next/drivers/clk/aspeed/clk-aspeed.c

Source group: `group-001091-462e8c76b963`
Grouped report: `Docs/researches/groups/group-001091-462e8c76b963_research.md`

## `sources/bpf-next/drivers/clk/aspeed/clk-aspeed.c`
AST2400/AST2500 clock and reset controller implementation. It defines register layout, static gate metadata, SoC-specific divider tables and PLL parsers (`aspeed_ast2400_calc_pll`, `aspeed_ast2500_calc_pll`), custom gate ops that assert reset before ungating clocks, reset-controller ops, early `CLK_OF_DECLARE` init for essential clocks, and a platform probe that registers the broader gate/divider tree. Dependencies are syscon/regmap, OF, the common clock framework, and dt-bindings. Risks/study notes: early-init and platform-probe paths share global state (`aspeed_clk_data`, `scu_base`); some TODOs note missing parent/mux knowledge; several `clk_hw_register_*` calls return heap-backed clocks without visible teardown because they are intended to live for system lifetime.
