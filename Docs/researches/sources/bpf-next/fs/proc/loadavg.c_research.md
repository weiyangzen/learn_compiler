# Research: sources/bpf-next/fs/proc/loadavg.c

Source group: `group-003653-6bc9d691bfa0`
Grouped report: `Docs/researches/groups/group-003653-6bc9d691bfa0_research.md`

## `sources/bpf-next/fs/proc/loadavg.c`
- Purpose: implements `/proc/loadavg`.
- Important symbols/config: `loadavg_proc_show()`, `proc_loadavg_init()`, `pde_make_permanent()`. Reads `get_avenrun()`, `nr_running()`, `nr_threads`, and pid namespace IDR cursor.
- Dependencies/integration: uses seq_file and procfs single-entry helper `proc_create_single()`.
- Risks/study notes: output mixes global scheduler counters with current task’s active pid namespace cursor. The last field is derived as `idr_get_cursor(...) - 1`, so study namespace semantics if output interpretation matters.
