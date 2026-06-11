# Research: sources/bpf-next/fs/btrfs/async-thread.c

Source group: `group-003528-9e763b4e4419`
Grouped report: `Docs/researches/groups/group-003528-9e763b4e4419_research.md`

## `sources/bpf-next/fs/btrfs/async-thread.c`
- Purpose: custom Btrfs workqueue wrapper adding adaptive concurrency and ordered completion semantics on top of kernel workqueues.
- Key flow: `btrfs_alloc_workqueue()` / `btrfs_alloc_ordered_workqueue()` create queues; `btrfs_init_work()` initializes `struct btrfs_work`; `btrfs_queue_work()` tracks pending depth and optionally chains ordered work on `ordered_list`; `btrfs_work_helper()` runs the main callback, applies threshold-based tuning, and if needed finalizes ordered callbacks through `run_ordered_work()`.
- Integration/risk notes: synchronization is the core of this file: `pending` + `thresh_exec_hook()` drive `workqueue_set_max_active()`, `WORK_DONE_BIT`/`WORK_ORDER_DONE_BIT` serialize ordered completions, and `smp_mb__before_atomic()` pairs with `smp_rmb()` so ordered callbacks observe prior writes. The `free_self` path is a subtle lifetime defense against work item recycling deadlocks.
