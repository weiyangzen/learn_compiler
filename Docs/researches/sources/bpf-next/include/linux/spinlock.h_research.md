# Research: sources/bpf-next/include/linux/spinlock.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/spinlock.h`
- Purpose / key symbols / deps: top-level generic spinlock/rwlock API assembler. It stitches together type definitions (`spinlock_t`, `raw_spinlock_t`), arch hooks (`arch_spin_*`), UP/SMP backends, PREEMPT_RT remapping, lockdep/debug behavior, memory-order helper `smp_mb__after_spinlock()`, atomic lock-coupling helpers, bucket-spinlock allocation, and many RAII-style `DEFINE_LOCK_GUARD_*` constructors. Major config pivots are `CONFIG_SMP`, `CONFIG_DEBUG_SPINLOCK`, `CONFIG_DEBUG_LOCK_ALLOC`, and `CONFIG_PREEMPT_RT`.
- Integration / risks / study notes: this is the semantic center of Linux spinlock behavior visible to most code, but much behavior is delegated to `asm/spinlock.h`, `spinlock_api_{smp,up}.h`, `spinlock_rt.h`, and lockdep/MMIO barrier helpers. Key risks are build-mode-dependent semantics (`spin_is_locked()` degenerates on UP non-debug, RT turns spinlocks into rt_mutex-based sleepable locks, irqsave forms differ between SMP and UP), and correctness depends on understanding the explicit acquire/release annotations and barrier commentary.
