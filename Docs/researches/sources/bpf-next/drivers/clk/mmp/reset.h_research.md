# Research: sources/bpf-next/drivers/clk/mmp/reset.h

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mmp/reset.h`
- Purpose: internal header for the MMP reset-controller glue.
- Important symbols: `struct mmp_clk_reset_cell`, `struct mmp_clk_reset_unit`, optional stubbed `mmp_clk_reset_register()` under `!CONFIG_RESET_CONTROLLER`.
- Dependencies/integration: used by SoC init code and `reset.c`.
- Risks/study notes: the inversion flag is defined but unimplemented in visible code, so consumers should not rely on it from this subset.
