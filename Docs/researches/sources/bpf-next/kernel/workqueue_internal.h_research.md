# Research: sources/bpf-next/kernel/workqueue_internal.h

Source group: `group-003955-88d36578bbe9`
Grouped report: `Docs/researches/groups/group-003955-88d36578bbe9_research.md`

## `sources/bpf-next/kernel/workqueue_internal.h`
Purpose: internal header shared by workqueue core and closely related kernel code. It defines the private `struct worker` execution state and exposes scheduler hook entry points.

Important symbols/configuration:
- `struct worker` carries queue-execution state:
  - queue membership via `entry`/`hentry`
  - current execution fields: `current_work`, `current_func`, `current_pwq`, `current_at`, `current_start`, `current_color`
  - lifecycle/accounting: `sleeping`, `last_func`, `scheduled`, `task`, `pool`, `node`, `last_active`, `flags`, `id`
  - debug text: `desc`
  - rescuer binding: `rescue_wq`
- `current_wq_worker()` is the key helper to detect whether `current` is a workqueue worker, guarded by `in_task()` and `PF_WQ_WORKER`.
- Declares scheduler/workqueue bridge hooks: `wq_worker_running()`, `wq_worker_sleeping()`, `wq_worker_tick()`, `wq_worker_last_func()`.

Dependencies:
- Includes public `linux/workqueue.h` plus `kthread.h` and `preempt.h`.
- Relies on externally defined `WORKER_DESC_LEN`, `PF_WQ_WORKER`, `struct pool_workqueue`, and `struct workqueue_struct`.

Integration role:
- This header is the shared contract between `workqueue.c` and code that needs worker identity/scheduler callbacks.
- The `worker` layout is central to pool bookkeeping, debugging output, rescuer behavior, and scheduler-based concurrency management.

Risks:
- Fields have implicit locking rules defined in `workqueue.c`; this header alone is not sufficient for safe mutation.
- `current_wq_worker()` depends on `PF_WQ_WORKER` correctness; stale flag handling would affect scheduler hooks and identity/debug features.

Study notes:
- Use this header together with the locking-rule block in `workqueue.c`; the struct comments explicitly defer that context there.
- The `scheduled` list and `current_*` fields are the most important for understanding collision handling, chained work, and flush barriers.
