# Research: sources/bpf-next/kernel/locking/qspinlock_paravirt.h

Source group: `group-003921-8e3a10701592`
Grouped report: `Docs/researches/groups/group-003921-8e3a10701592_research.md`

## `sources/bpf-next/kernel/locking/qspinlock_paravirt.h`
- Purpose: paravirtualized qspinlock slowpath extensions that replace busy spinning with `pv_wait()`/`pv_kick()` hypervisor-assisted blocking.
- Important symbols/config: `_Q_SLOW_VAL`, `enum vcpu_state`, `struct pv_node`, `pv_hybrid_queued_unfair_trylock()`, `set_pending()`, `trylock_clear_pending()`, PV hash table (`pv_hash_entry`, `pv_lock_hash`, `__pv_init_lock_hash()`), `pv_wait_node()`, `pv_kick_node()`, `pv_wait_head_or_lock()`, and `__pv_queued_spin_unlock_slowpath()`.
- Dependencies: requires paravirt hooks `pv_wait()`/`pv_kick()`, boot-time large hash allocation, qspinlock event counters, and architecture-specific `asm/qspinlock_paravirt.h`.
- Integration role: changes qspinlock queue waiters from spinning CPUs into hash-addressable halted vCPUs, while preserving fairness via queued mode and allowing controlled lock stealing in hybrid mode.
- Risks: hash-table consistency is critical; unlock must unhash before releasing `_Q_SLOW_VAL`; hybrid unfair mode intentionally trades strict fairness for performance until pending is visible.
- Study notes: the big conceptual split is between queue-node parking (`pv_wait_node`) and queue-head lock acquisition (`pv_wait_head_or_lock`).
