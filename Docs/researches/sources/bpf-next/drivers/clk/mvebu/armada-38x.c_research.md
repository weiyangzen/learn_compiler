# Research: sources/bpf-next/drivers/clk/mvebu/armada-38x.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mvebu/armada-38x.c`
- Purpose: Armada 38x core-clock and gating-clock setup from SAR fields.
- Important symbols: `armada_38x_tclk_frequencies[]`, `armada_38x_cpu_frequencies[]`, ratio tables for `l2clk` and `ddrclk`.
- Dependencies/integration: hooks into `mvebu_coreclk_setup()` and `mvebu_clk_gating_setup()` via `CLK_OF_DECLARE()`.
- Risks/study notes: many select values are zero/unsupported; gating descriptors include multiple USB, SATA, XOR, and crypto clocks with no special handling beyond common gate registration.
