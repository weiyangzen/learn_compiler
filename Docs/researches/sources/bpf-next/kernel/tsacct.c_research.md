# Research: sources/bpf-next/kernel/tsacct.c

Source group: `group-003953-088e9169ace1`
Grouped report: `Docs/researches/groups/group-003953-088e9169ace1_research.md`

## `sources/bpf-next/kernel/tsacct.c`
- Purpose: taskstats/system-accounting helpers for basic and extended per-task accounting, including elapsed times, CPU times, IDs, fault counts, and memory/io integrals.
- Important symbols: `bacct_add_tsk()` fills core `taskstats`; `xacct_add_tsk()` populates extended fields under `CONFIG_TASK_XACCT`; `acct_update_integrals()` / `acct_account_cputime()` maintain memory-time integrals.
- Dependencies/config: uses scheduler cputime helpers, task/mm state, namespaces for UID/GID/PID translation, and optional `CONFIG_TASK_IO_ACCOUNTING`.
- Integration role: feeds the taskstats/accounting ABI with normalized microsecond/KB-oriented values derived from task and mm state.
- Risks: units are easy to misread (`pages-nsec/1024` converted later, microseconds vs seconds fields); `ac_btime` clamps to `U32_MAX` while `ac_btime64` preserves full range; integral accounting is skipped for kthreads/tasks without `mm`.
- Study notes: `bacct_add_tsk()` is the main ABI packer; the integral helpers are incremental maintenance for fields that `xacct_add_tsk()` later reports.
