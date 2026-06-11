# Research: sources/bpf-next/kernel/locking/spinlock_debug.c

Source group: `group-003921-8e3a10701592`
Grouped report: `Docs/researches/groups/group-003921-8e3a10701592_research.md`

## `sources/bpf-next/kernel/locking/spinlock_debug.c`
- Purpose: debug implementations and invariant checks for raw spinlocks and rwlocks.
- Important symbols/config: `__raw_spin_lock_init()`, `__rwlock_init()`, `debug_spin_lock_before/after()`, `debug_spin_unlock()`, raw lock operations `do_raw_spin_lock/trylock/unlock()`, and rwlock counterparts under `!CONFIG_PREEMPT_RT`. Ownership metadata is tracked with `magic`, `owner`, and `owner_cpu`.
- Dependencies: depends on arch lock primitives, lockdep/debug lock state, NMI/interrupt helpers, and stack dumping.
- Integration role: wraps architecture locks with misuse detection for recursion, wrong-owner unlocks, bad magic, and similar invariants.
- Risks: debug-only owner tracking is authoritative only for debug builds; PREEMPT_RT excludes rwlock debug bodies here because rwlocks are substituted.
- Study notes: useful for understanding what invariants non-debug code assumes but does not check at runtime.
