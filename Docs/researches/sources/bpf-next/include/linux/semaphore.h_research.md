# Research: sources/bpf-next/include/linux/semaphore.h

Source group: `group-003810-a567e623297f`
Grouped report: `Docs/researches/groups/group-003810-a567e623297f_research.md`

## `sources/bpf-next/include/linux/semaphore.h`
- Purpose: kernel counting/binary semaphore API and type definition.
- Important symbols/configuration: defines `struct semaphore`, static/dynamic initializers (`__SEMAPHORE_INITIALIZER`, `DEFINE_SEMAPHORE`, `sema_init()`), down/up APIs, and optional hung-task tracking via `CONFIG_DETECT_HUNG_TASK_BLOCKER`. Notably, this implementation uses `first_waiter` instead of a full waiter list in the public struct.
- Dependencies/integration/risk/study notes: depends on spinlocks and internal waiter management in `kernel/locking/semaphore.c`. Risks are misuse versus mutexes, especially ownership differences called out in comments, and reliance on opaque internals not being accessed directly. Study `down*()` semantics and the initializer macros first.
