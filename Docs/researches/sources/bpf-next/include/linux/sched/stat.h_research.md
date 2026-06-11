# Research: sources/bpf-next/include/linux/sched/stat.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/stat.h`
Purpose: exported scheduler/fork counters and query helpers. It provides process/thread count interfaces and a small config probe for `CONFIG_SCHED_INFO`.
Key symbols: `total_forks`, `nr_threads`, per-CPU `process_counts`, `nr_processes()`, `nr_running()`, `single_task_running()`, `nr_iowait*()`, `sched_info_on()`, `force_schedstat_enabled()`.
Integration / risks / study notes: comments explicitly warn that most counters are unlocked and only reliable in narrow cases. Tooling should treat them as approximate snapshots unless paired with stronger synchronization elsewhere.
