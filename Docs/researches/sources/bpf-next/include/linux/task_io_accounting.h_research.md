# Research: sources/bpf-next/include/linux/task_io_accounting.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/task_io_accounting.h`
- Purpose: per-task accounting payload for character and block I/O statistics.
- Important symbols: `struct task_io_accounting` with `rchar`, `wchar`, `syscr`, `syscw`, `read_bytes`, `write_bytes`, `cancelled_write_bytes`.
- Configuration/dependencies: fields are conditionally present under `CONFIG_TASK_XACCT` and `CONFIG_TASK_IO_ACCOUNTING`; intended to arrive indirectly through `sched.h`.
- Integration role: storage attached to tasks and aggregated elsewhere for `/proc`, taskstats, and accounting consumers.
- Risks/study notes: layout changes with config, so code must not assume all counters exist; `cancelled_write_bytes` is explicitly modeled separately to preserve information about negated writeback.
