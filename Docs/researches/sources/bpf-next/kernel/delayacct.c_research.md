# Research: sources/bpf-next/kernel/delayacct.c

Source group: `group-003911-ee23bebce6b8`
Grouped report: `Docs/researches/groups/group-003911-ee23bebce6b8_research.md`

## `sources/bpf-next/kernel/delayacct.c`
- Purpose: per-task delay accounting infrastructure feeding taskstats and runtime introspection.
- Important symbols/configuration: `DEFINE_STATIC_KEY_FALSE(delayacct_key)` and `delayacct_on` control fast-path enablement; `delayacct_init()` creates the `task_delay_info` slab and initializes `init_task`; `delayacct_end()` updates totals/counts/min/max/timestamps; start/end wrappers cover `blkio`, `swapin`, `freepages`, `thrashing`, `compact`, `wpcopy`, and `irq`.
- Dependencies/integration: ties into `taskstats`, `sched_info`, `task_cputime`, `local_clock()`, `ktime_get_real_ts64()`, sysctl (`kernel.task_delayacct`), and boot parameter `delayacct`.
- Risks/study notes: overflow is handled by zeroing saturated totals; `delayacct_add_tsk()` intentionally snapshots some scheduler fields without locking; callers must ensure `tsk->delays` exists before using per-task delay fields.
