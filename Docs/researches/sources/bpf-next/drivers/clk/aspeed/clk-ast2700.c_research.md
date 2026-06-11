# Research: sources/bpf-next/drivers/clk/aspeed/clk-ast2700.c

Source group: `group-001091-462e8c76b963`
Grouped report: `Docs/researches/groups/group-001091-462e8c76b963_research.md`

## `sources/bpf-next/drivers/clk/aspeed/clk-ast2700.c`
Data-driven AST2700 clock driver covering two SCUs (`scu0` and `scu1`). It defines a generic `ast2700_clk_info` schema for fixed/fixed-factor/display/pll/mux/divider/gate/uart-pll clocks, large static clock descriptor tables, helper constructors that derive rates from hardware registers, custom gate ops for clear-on-enable semantics, and a single probe that walks the descriptor array, registers each clock, adds the OF provider, and creates an auxiliary reset device. Dependencies are platform/auxiliary bus infrastructure, clk-provider APIs, dt-bindings, and direct MMIO access. Risks/study notes: correctness depends heavily on descriptor ordering because parent `clk_hw` pointers are resolved from previously registered IDs; some helpers branch on revision register contents and strap bits, so silicon-version-specific behavior is embedded in rate derivation.
