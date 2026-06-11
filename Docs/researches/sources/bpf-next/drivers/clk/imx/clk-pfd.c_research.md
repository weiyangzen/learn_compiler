# Research: sources/bpf-next/drivers/clk/imx/clk-pfd.c

Source group: `group-001105-3168e0f97c48`
Grouped report: `Docs/researches/groups/group-001105-3168e0f97c48_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-pfd.c`
- Purpose: original i.MX PFD clock implementation for PFD blocks that use SET/CLR shadow registers and a 6-bit fractional field.
- Important symbols: `clk_pfd`, `clk_pfd_enable/disable`, `clk_pfd_recalc_rate`, `clk_pfd_determine_rate`, `imx_clk_hw_pfd()`.
- Dependencies: CCF plus MMIO conventions where each register contains four PFDs and their gate bits/fractions are packed per 8-bit lane.
- Integration role: reusable helper used by SoC clock drivers such as i.MXRT1050 to expose PFD outputs as normal clocks.
- Risks/study notes: valid fraction range is clamped to 12..35; enable state is inverted relative to gate bit; no explicit locking, so concurrency expectations come from caller/hardware semantics.
