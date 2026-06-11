# Research: sources/bpf-next/kernel/locking/mutex.c

Source group: `group-003921-8e3a10701592`
Grouped report: `Docs/researches/groups/group-003921-8e3a10701592_research.md`

## `sources/bpf-next/kernel/locking/mutex.c`
- Purpose: main non-`PREEMPT_RT` sleeping mutex implementation, including fastpath `cmpxchg` acquisition/release, waiter queue management, optimistic spinning, ww-mutex integration, tracing, and the exported public APIs such as `mutex_lock()`, `mutex_unlock()`, and `mutex_trylock()`.
- Important symbols/config: `lock->owner` packs `task_struct *` plus `MUTEX_FLAG_WAITERS/HANDOFF/PICKUP`; core helpers are `__mutex_trylock_common()`, `__mutex_add_waiter()`, `__mutex_remove_waiter()`, `__mutex_handoff()`, `__mutex_lock_common()`, `__mutex_unlock_slowpath()`. Large behavior splits exist under `CONFIG_DEBUG_LOCK_ALLOC`, `CONFIG_MUTEX_SPIN_ON_OWNER`, and `CONFIG_PREEMPT_RT`.
- Dependencies: relies on `kernel/locking/mutex.h` private waiter/owner helpers, `ww_mutex.h` for wound/wait ordering, `osq_lock` for optimistic spinner serialization, scheduler blocked-on state helpers, `wake_q`, hung-task hooks, tracepoints from `trace/events/lock.h`, and lockdep/debug helpers.
- Integration role: this is the generic mutex backend used by regular kernel mutex APIs when not substituting with RT mutexes. It bridges lockdep/debug semantics, scheduler sleeping, fair-ish handoff, optional owner spinning, and ww-mutex deadlock avoidance.
- Risks: correctness depends on exact memory-ordering of owner-bit transitions and handoff protocol; speculative owner dereferences in spin paths are intentionally fragile; waiter ordering differs for plain mutex vs ww-mutex; signal/kill paths must stay serialized with unlock wakeups to avoid lost wakeups.
- Study notes: follow the lifecycle around `__mutex_lock_common()` and `__mutex_unlock_slowpath()` first, then layer on `MUTEX_FLAG_HANDOFF/PICKUP`, and only after that read the optimistic spinning path.
