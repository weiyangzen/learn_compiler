# Research: sources/bpf-next/drivers/cpufreq/spear-cpufreq.c

Source group: `group-001218-2d77b3d081d5`
Grouped report: `Docs/researches/groups/group-001218-2d77b3d081d5_research.md`

## `sources/bpf-next/drivers/cpufreq/spear-cpufreq.c`
- Purpose: ST SPEAr cpufreq driver using DT-provided `cpufreq_tbl` values and the clock framework. Global state stores the CPU clock, transition latency, and generated frequency table.
- Mechanisms: probe reads `clock-latency` and `cpufreq_tbl` from CPU0’s OF node, allocates a cpufreq table, gets `cpu_clk`, and registers the driver. Normal targets call `clk_set_rate()` directly, but SPEAr1340 is special: it chooses a source clock (`sys_syn_clk`, `pll1_clk`, `pll2_clk`, `pll3_clk`) via `spear1340_cpu_get_possible_parent()` and then retargets the sys clock parent in `spear1340_set_cpu_rate()`.
- Risks/study notes: the SPEAr1340 path hardcodes source-selection ranges and assumes source clocks run at 2x intended CPU rate. This file is mostly clock-tree orchestration; there is no visible voltage or thermal coordination.
