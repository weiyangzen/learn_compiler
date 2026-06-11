# Research: sources/bpf-next/drivers/clk/mvebu/common.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mvebu/common.c`
- Purpose: shared MVEBU infrastructure for SAR-derived core clocks and generic gating-clock providers, plus SSCG correction logic.
- Important symbols: `kirkwood_fix_sscg_deviation()` computes spread-spectrum deviation from an `sscg` node; `mvebu_coreclk_setup()` registers TCLK, CPUCLK, ratio clocks, and optional refclk; `mvebu_clk_gating_setup()` registers gate clocks and a syscore suspend/resume hook.
- Dependencies/integration: central utility used by multiple Armada/Dove/Kirkwood/Orion files; gating providers use a global singleton `ctrl`.
- Risks/study notes: `mvebu_clk_gating_setup()` explicitly refuses multiple instances because of the global `ctrl`; suspend/resume for gating just snapshots/restores one register, so mixed ownership outside this driver could race.
