# Research: sources/bpf-next/include/linux/local_lock_internal.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/local_lock_internal.h`
- Purpose: backend implementation of local locks, split between !PREEMPT_RT and PREEMPT_RT semantics.
- Important symbols: !RT `local_lock_t` / `local_trylock_t` context-lock structs with optional lockdep owner tracking; `INIT_LOCAL_LOCK`, `__local_lock*`, `__local_trylock*`, `__this_cpu_local_lock`; RT remaps these to per-CPU `spinlock_t`.
- Dependencies/integration: uses percpu helpers, irqflags, lockdep, debug locks, current task tracking, and scheduler/RT spinlock behavior.
- Risks/study notes: trylock behavior is explicitly limited in NMI/HARDIRQ on PREEMPT_RT; `__local_lock_is_locked` has preconditions about disabled preemption/migration; generic macros rely on `_Generic`, so type mismatch between `local_lock_t` and `local_trylock_t` matters.
