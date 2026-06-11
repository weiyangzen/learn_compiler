# Research: sources/binutils-gdb/gold/workqueue.cc

Source group: `group-000450-309a7da3b4a1`
Grouped report: `Docs/researches/groups/group-000450-309a7da3b4a1_research.md`

## `sources/binutils-gdb/gold/workqueue.cc`
- Purpose: core task scheduler for gold, handling ready queues, waiting-on-token queues, lock release, wakeups, and optional task timing/debug logging.
- Important symbols/configuration: `Task_list` method implementations; `Workqueue_threader_single`; `Workqueue::{queue, queue_soon, queue_next, process, find_and_run_task, release_locks, return_or_queue}`; counters `running_` and `waiting_`.
- Dependencies: `options.h`, `timer.h`, `workqueue.h`, `workqueue-internal.h`, and thread primitives from `gold-threads.h`.
- Integration role: this is the execution engine for almost all post-option linker work. Tasks declare dependencies via `Task_token`s, and the workqueue decides when/how they run.
- Notable behavior: maintains two runnable queues (`first_tasks_` for priority/soon work, `tasks_` for normal work); when a task finishes, `release_locks` may immediately hand back a newly runnable task to the same worker to reduce latency; debug builds time each task.
- Risks: concurrency correctness is subtle and distributed across queue state, token waiting lists, and threader callbacks; starvation/fairness is intentionally biased toward `queue_soon`/`queue_next`.
- Study notes: the control-flow center is `find_and_run_task`; pairing it with `release_locks` explains nearly all scheduling decisions.
