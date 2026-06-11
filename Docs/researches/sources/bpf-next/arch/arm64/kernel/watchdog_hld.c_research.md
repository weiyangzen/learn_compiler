# Research: sources/bpf-next/arch/arm64/kernel/watchdog_hld.c

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/watchdog_hld.c`
Purpose: arm64 hard-lockup detector frequency handling. `hw_nmi_get_sample_period()` scales the perf watchdog period from hardware max CPU frequency with a 5 GHz fallback, `arch_perf_nmi_is_available()` validates that PMU interrupts are true NMIs, and a cpufreq policy notifier asks each related CPU to recompute the period through `watchdog_perf_update_period()`. Dependencies are cpufreq, the perf/NMI watchdog framework, and the arm PMU IRQ mode helper. Risks: the fallback max frequency is a heuristic tradeoff, and the notifier logic is deliberately per-CPU to avoid races during watchdog event creation.
