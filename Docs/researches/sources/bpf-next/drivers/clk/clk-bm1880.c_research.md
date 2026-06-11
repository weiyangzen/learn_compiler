# Research: sources/bpf-next/drivers/clk/clk-bm1880.c

Source group: `group-001095-5a76986eeaf4`
Grouped report: `Docs/researches/groups/group-001095-5a76986eeaf4_research.md`

## `sources/bpf-next/drivers/clk/clk-bm1880.c`
- Purpose: Bitmain BM1880 SoC clock controller driver; exposes PLL, divider, mux, gate, and composite clocks from two MMIO regions (`pll_base`, `sys_base`) to the common clock framework and DT consumers.
- Important symbols/config: large static clock description tables (`bm1880_pll_clks`, `bm1880_div_clks`, `bm1880_mux_clks`, `bm1880_gate_clks`, `bm1880_composite_clks`), custom PLL/divider ops (`bm1880_pll_ops`, `bm1880_clk_div_ops`), divider lookup tables `bm1880_div_table_[0-4]`, and `bm1880_clk_probe()` which maps resources, allocates `clk_hw_onecell_data`, registers every clock, then publishes `of_clk_hw_onecell_get`.
- Dependencies/integration/risk/study notes: depends on generic helpers from `clk-provider.h`, especially mux/gate/composite/divider registration; notable integration detail is reuse of generic composite registration while embedding a custom divider with fallback `initval` when bit 3 is clear. Risks include ignored return values in probe for all registration phases, hard-coded “critical/ignore-unused” policy based on limited hardware knowledge, and custom divider semantics (`BIT(3)` check, `ALLOW_ZERO|ONE_BASED`) that differ from generic divider assumptions.
