# Research: sources/bpf-next/drivers/cpufreq/vexpress-spc-cpufreq.c

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpufreq/vexpress-spc-cpufreq.c`
Purpose: Versatile Express SPC cpufreq driver for ARM big.LITTLE systems, supporting both ordinary per-cluster frequency control and virtualized cluster merging when `CONFIG_BL_SWITCHER` is enabled. Important symbols: `clk[]`, `freq_table[]`, `cluster_usage[]`, `ve_spc_cpufreq_set_rate()`, `merge_cluster_tables()`, cluster get/put helpers, and the bL-switcher notifier. Integration/risk: depends on OPP-derived cpufreq tables, per-cluster clocks, topology package IDs, and optional bL switcher hooks; key risks are virtual-frequency translation (`ACTUAL_FREQ`/`VIRT_FREQ`), duplicate merged table handling, and cluster clock rollback behavior. Study note: this is the clearest example here of cpufreq policy virtualization across asymmetric clusters.
