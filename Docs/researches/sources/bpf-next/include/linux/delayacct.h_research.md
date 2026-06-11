# Research: sources/bpf-next/include/linux/delayacct.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/delayacct.h`
- Purpose: per-task delay accounting structures and inline hooks.
- Important symbols/config: `struct task_delay_info` holds timing/counter fields for blkio, swapin, reclaim, thrashing, compaction, wp-copy, and IRQ delays; static key `delayacct_key`; init/free and event boundary helpers like `delayacct_blkio_start/end`.
- Dependencies/integration: tied to `task_struct->delays`, taskstats UAPI, slab cache allocation, jump labels, and current task context.
- Risks/study notes: almost all runtime overhead is gated twice: compile-time `CONFIG_TASK_DELAY_ACCT` and runtime `static_branch_unlikely(&delayacct_key)`. Callers must pair start/end hooks correctly and only expect stats when the task has an allocated `delays` object.
