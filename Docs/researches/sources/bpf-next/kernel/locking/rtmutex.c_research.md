# Research: sources/bpf-next/kernel/locking/rtmutex.c

Source group: `group-003921-8e3a10701592`
Grouped report: `Docs/researches/groups/group-003921-8e3a10701592_research.md`

## `sources/bpf-next/kernel/locking/rtmutex.c`
- Purpose: core RT mutex implementation with priority inheritance, wait-tree ordering, deadlock detection, optional ww-mutex support, and RT lock substitution helpers.
- Important symbols/config: owner bit `RT_MUTEX_HAS_WAITERS`; waiter structures are ordered by priority/deadline via `waiter_update_prio()`, `rt_waiter_node_less()`, and RB trees. Core flows are `try_to_take_rt_mutex()`, `task_blocks_on_rt_mutex()`, `rt_mutex_adjust_prio_chain()`, `rt_mutex_slowlock_block()`, `rt_mutex_slowunlock()`, `rtlock_slowlock_locked()`. Major compile-time splits: `WW_RT`, `CONFIG_DEBUG_RT_MUTEXES`, `RT_MUTEX_BUILD_MUTEX`, `RT_MUTEX_BUILD_SPINLOCKS`, `CONFIG_SMP`.
- Dependencies: relies on `rtmutex_common.h`, scheduler PI fields (`pi_lock`, `pi_blocked_on`, `pi_waiters`), `wake_q`, deadline/RT scheduler state, lock event tracing, and optional ww-mutex helpers.
- Integration role: this is the engine behind exported rtmutex APIs, futex PI operations, and the PREEMPT_RT substitutions for mutexes/spinlocks/rwlocks.
- Risks: chain-walk logic is highly stateful and lock-order-sensitive; waiter-bit transitional states are deliberate and easy to break; ww-mutex cycles intentionally weaken deadlock reporting in some cases; multiple modes compile from the same file, so changes can affect mutex, futex, and RT-lock paths together.
- Study notes: start with owner/waiters-bit semantics, then `try_to_take_rt_mutex()`, then unlock/wakeup, and only then tackle `rt_mutex_adjust_prio_chain()`.
