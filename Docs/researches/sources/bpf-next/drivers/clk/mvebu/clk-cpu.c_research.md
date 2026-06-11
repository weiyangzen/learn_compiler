# Research: sources/bpf-next/drivers/clk/mvebu/clk-cpu.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mvebu/clk-cpu.c`
- Purpose: per-CPU clock driver for MVEBU systems with optional PMSU-backed dynamic frequency scaling.
- Important symbols: `struct cpu_clk`; register offsets `SYS_CTRL_CLK_DIVIDER_*`; separate online/offline set-rate paths `clk_cpu_on_set_rate()` and `clk_cpu_off_set_rate()`.
- Dependencies/integration: DT compatible `"marvell,armada-xp-cpu-clock"`; optional second MMIO resource for PMU DFS registers; uses `mvebu_pmsu_dfs_request()` for live CPU DFS.
- Risks/study notes: `clk_cpu_set_rate()` branches on `__clk_is_enabled(hwclk->clk)` to decide online vs offline semantics; the global `clks`/`clk_data` storage and manual name allocation imply singleton usage and no teardown path.
