# Research: sources/bpf-next/drivers/clk/mvebu/armada-370.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mvebu/armada-370.c`
- Purpose: Armada 370 core-clock and gating-clock setup driven from SAR fields and common MVEBU helper APIs.
- Important symbols: SAR decoding for `tclk`, `cpuclk`, and CPU-to-NB/HCLK/DRAM ratios; SSCG handling via `a370_is_sscg_enabled()` and `kirkwood_fix_sscg_deviation()`.
- Dependencies/integration: `mvebu_coreclk_setup()` plus optional gating node `"marvell,armada-370-gating-clock"` and `mvebu_clk_gating_setup()`.
- Risks/study notes: ratio tables contain many `{0,1}` placeholders for unsupported modes; unsupported CPU select values log errors and return zero-rate clocks.
