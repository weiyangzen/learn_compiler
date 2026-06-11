# Research: sources/bpf-next/drivers/clk/mvebu/ap-cpu-clk.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mvebu/ap-cpu-clk.c`
- Purpose: runtime-adjustable CPU cluster clock controller for Armada AP806/AP807, using syscon/regmap access to DFS registers.
- Important symbols: `struct cpu_dfs_regs` captures per-SoC register layout; `ap806_dfs_regs` vs `ap807_dfs_regs`; `ap_cpu_clk_set_rate()` writes divider fields, asserts force/reload bits, then polls a ratio-stable status bit.
- Dependencies/integration: DT compatibles `"marvell,ap806-cpu-clock"` and `"marvell,ap807-cpu-clock"`; parent clock(s) come from the AP system-controller clock provider; unique names are generated with `ap_cp_unique_name()`.
- Risks/study notes: cluster enumeration infers AP806 cluster count from enabled CPU HWIDs; there is no explicit locking around regmap writes; `determine_rate()` caps divider at `32` and truncates via integer division.
