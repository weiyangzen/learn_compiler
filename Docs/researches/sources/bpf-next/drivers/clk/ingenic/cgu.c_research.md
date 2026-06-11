# Research: sources/bpf-next/drivers/clk/ingenic/cgu.c

Source group: `group-001106-5e0fd25eddf2`
Grouped report: `Docs/researches/groups/group-001106-5e0fd25eddf2_research.md`

## `sources/bpf-next/drivers/clk/ingenic/cgu.c`
- Generic Ingenic CGU engine implementing PLL, mux, divider, fixed-divider, gate, and custom-clock behavior from descriptor tables; key symbols are `ingenic_pll_*` ops, `ingenic_clk_*` ops, `ingenic_register_clock()`, `ingenic_cgu_new()`, and `ingenic_cgu_register_clocks()`.
- This is the main integration layer for all Ingenic SoC files: each `ingenic_cgu_clk_info[]` entry becomes a registered `clk`; risks are descriptor-driven `BUG_ON()` failures, parent-index translation through sparse `-1` arrays, and hardware stability depending entirely on correct `busy_bit`/`stable_bit`/divider-table metadata.
