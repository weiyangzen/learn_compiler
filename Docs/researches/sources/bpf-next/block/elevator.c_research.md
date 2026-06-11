# Research: sources/bpf-next/block/elevator.c

Source group: `group-000965-024a9e914a9c`
Grouped report: `Docs/researches/groups/group-000965-024a9e914a9c_research.md`

## `sources/bpf-next/block/elevator.c`
- Core I/O scheduler framework for blk-mq queues: registration, lookup, request-merge helpers, request hash/RB-tree support, sysfs switching, and queue attach/detach.
- Important symbols: `elv_merge()`, `elv_attempt_insert_merge()`, `elv_rqhash_*()`, `elv_rb_*()`, `elv_register()/elv_unregister()`, `elevator_set_default()/elevator_set_none()`, and sysfs handlers `elv_iosched_show()/store()`.
- Scheduler switching is mediated by `struct elv_change_ctx` and `elevator_change()` / `elevator_switch()`, which freeze and quiesce queues, allocate scheduler resources, detach the old scheduler, and attach/register the new one.
- Dependencies include `elevator.h`, blk-mq scheduler resource allocation, kobject/sysfs, module refcounting, request merging helpers from `blk.h`, and queue freeze/update locks.
- Risks: the switch path is lock-heavy and failure-sensitive; fallback behavior intentionally prefers leaving the queue on `"none"` rather than attempting complex rollback. The merge hash also lazily scrubs non-mergeable requests when encountered.
- Study notes: the hot data-path pieces are `elv_merge()` and the request hash helpers; the control-plane path is `elv_iosched_store()` -> `elevator_change()`.
