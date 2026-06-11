# Research: sources/bpf-next/include/linux/task_io_accounting_ops.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/task_io_accounting_ops.h`
- Purpose: inline helpers to mutate and aggregate `task_io_accounting`.
- Important symbols: `task_io_account_read/write/cancelled_write()`, `task_io_get_inblock()/oublock()`, `task_io_accounting_init()`, `task_blk_io_accounting_add()`, `task_chr_io_accounting_add()`, `task_io_accounting_add()`.
- Dependencies: `current` and `task_struct` from `sched.h`; `memset`.
- Integration role: gives filesystem/block paths cheap per-task byte accounting and summary aggregation helpers.
- Risks/study notes: operations are plain increments with no locking or atomicity, assuming task-local access patterns; disabled-config variants compile to no-ops/zero, so callers must tolerate accounting being absent.
