# Research: sources/bpf-next/drivers/clk/mvebu/common.h

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mvebu/common.h`
- Purpose: shared definitions for MVEBU core-clock and gating-clock descriptors and helper prototypes.
- Important symbols: `struct coreclk_soc_desc`, `struct clk_gating_soc_desc`, `mvebu_coreclk_setup()`, `mvebu_clk_gating_setup()`, `kirkwood_fix_sscg_deviation()`.
- Dependencies/integration: included by all MVEBU SoC-specific clock sources in this subset.
- Risks/study notes: the descriptor API makes SoC files mostly declarative; correctness depends on SAR parsing callbacks returning sane rates for unsupported modes.
