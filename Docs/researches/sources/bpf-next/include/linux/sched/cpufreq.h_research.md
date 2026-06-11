# Research: sources/bpf-next/include/linux/sched/cpufreq.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/cpufreq.h`
Purpose: interface between scheduler utilization tracking and cpufreq governors/drivers. It lets cpufreq register per-CPU “update util” hooks and provides utility-to-frequency/perf mapping helpers.
Key symbols: `SCHED_CPUFREQ_IOWAIT`, `struct update_util_data`, `cpufreq_add_update_util_hook()`, `cpufreq_remove_update_util_hook()`, `cpufreq_this_cpu_can_update()`, `map_util_freq()`, `map_util_perf()`.
Integration / risks / study notes: almost all functionality is behind `CONFIG_CPU_FREQ`; consumers need to tolerate absence. The arithmetic helpers are simple scaling formulas and assume a sane `cap` domain from scheduler capacity tracking.
