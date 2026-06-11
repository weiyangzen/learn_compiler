# Research: sources/bpf-next/kernel/sched/cpufreq.c

Source group: `group-003932-7acf04ef7d94`
Grouped report: `Docs/researches/groups/group-003932-7acf04ef7d94_research.md`

## `sources/bpf-next/kernel/sched/cpufreq.c`
- Purpose: minimal scheduler-side glue for cpufreq update-util hooks.
- Important symbols: per-CPU RCU pointer `cpufreq_update_util_data`, `cpufreq_add_update_util_hook()`, `cpufreq_remove_update_util_hook()`, and `cpufreq_this_cpu_can_update()`.
- Dependencies/integration: governors such as schedutil publish callbacks here, and scheduler hot paths call those callbacks from RCU-sched read-side sections; `cpufreq_this_cpu_can_update()` consults policy topology and whether a local hook still exists.
- Risks/study notes: removal only nulls the RCU pointer; callers must synchronize via RCU before freeing backing memory. Hook installation assumes the per-CPU slot is empty and warns otherwise.
