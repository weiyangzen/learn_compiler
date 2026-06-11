# Research: sources/bpf-next/kernel/locking/spinlock_rt.c

Source group: `group-003921-8e3a10701592`
Grouped report: `Docs/researches/groups/group-003921-8e3a10701592_research.md`

## `sources/bpf-next/kernel/locking/spinlock_rt.c`
- Purpose: PREEMPT_RT substitution for spinlocks and rwlocks using rtmutex-based sleeping locks while preserving spinlock-like task-state and migration/RCU semantics.
- Important symbols/config: `rt_spin_lock/unlock/trylock`, `rt_spin_lock_unlock`, `rtlock_lock()`, `rtlock_might_resched()`, and RT rwlock wrappers `rt_read_lock/unlock`, `rt_write_lock/unlock`, `rt_read_trylock`, `rt_write_trylock`. It includes `rtmutex.c` with `RT_MUTEX_BUILD_SPINLOCKS` and `rwbase_rt.c` with RT-specific adapters.
- Dependencies: uses rtmutex core fast/slow paths, lockdep, RCU read-side locking, `migrate_disable()`, and saved-state helpers for `TASK_RTLOCK_WAIT`.
- Integration role: this is the core PREEMPT_RT semantic shift: “spinlocks” may sleep, but still disable migration and hold RCU read lock to emulate non-RT critical-section guarantees.
- Risks: code assuming raw spinlock non-sleeping behavior must not use these RT-substituted locks; unlock/trylock ordering mixes rtmutex semantics with lockdep and RCU bookkeeping, so misuse can create subtle state mismatches.
- Study notes: the key distinction is raw spinlocks vs RT spinlocks. This file implements the latter, not the raw non-sleeping primitives.
