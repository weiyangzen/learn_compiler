# Research: sources/bpf-next/fs/proc/uptime.c

Source group: `group-003653-6bc9d691bfa0`
Grouped report: `Docs/researches/groups/group-003653-6bc9d691bfa0_research.md`

## `sources/bpf-next/fs/proc/uptime.c`
- Purpose: implements `/proc/uptime`.
- Important symbols/config: `uptime_proc_show()`, `proc_uptime_init()`, permanent PDE marking. Aggregates idle time from `get_idle_time()` per CPU and uptime from boottime.
- Dependencies/integration: reuses `get_idle_time()` from `stat.c`, and adjusts boottime with time namespaces via `timens_add_boottime()`.
- Risks/study notes: the second field is summed idle time across CPUs, not wall-clock idle duration. Time namespace adjustment applies to uptime output but not to CPU idle accumulation.
