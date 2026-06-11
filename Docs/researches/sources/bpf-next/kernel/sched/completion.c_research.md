# Research: sources/bpf-next/kernel/sched/completion.c

Source group: `group-003931-4d93e9280370`
Grouped report: `Docs/researches/groups/group-003931-4d93e9280370_research.md`

## `sources/bpf-next/kernel/sched/completion.c`
- Purpose: implementation of the generic completion primitive, built on `swait` queues and a `done` counter.
- Important symbols: `complete()` and `complete_all()` signal waiters; `wait_for_completion*()` variants cover uninterruptible, interruptible, killable, timeout, and IO-accounted waits; `try_wait_for_completion()` and `completion_done()` provide non-blocking inspection.
- Dependencies: uses `struct completion`’s embedded `swait_queue_head`, raw spinlocks, task state transitions, timeout scheduling helpers, and completion lockdep hooks.
- Integration role: core synchronization primitive used widely across the kernel; here it is part of the scheduler utility build.
- Risks and study notes: `done == UINT_MAX` is the permanent “complete_all” state; wait paths decrement `done` unless in that state; `completion_done()` intentionally grabs/releases the wait lock to avoid racing with a concurrent `complete()` that still references the object.
