# Research: sources/bpf-next/drivers/clk/mvebu/armada-375.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mvebu/armada-375.c`
- Purpose: Armada 375 core and gating clock registration from a combined CPU/DDR/L2 SAR mode.
- Important symbols: `armada_375_get_tclk_freq()`, `armada_375_get_cpu_freq()`, ratio tables for `l2clk` and `ddrclk`, and gating descriptor array.
- Dependencies/integration: uses `mvebu_coreclk_setup()` and `mvebu_clk_gating_setup()` with separate `CLK_OF_DECLARE()` hooks.
- Risks/study notes: many SAR mode table entries are reserved/zero, so malformed boot straps produce zero clocks rather than fallback values.
