# Research: sources/bpf-next/arch/arc/include/asm/spinlock.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/spinlock.h`
Spinlock and rwlock implementations. With LL/SC it uses `llock/scond` retry loops plus explicit `smp_mb()` for acquire/release semantics; without LL/SC it falls back to `ex` or a mutexed `arch_rwlock_t`. Integration role is core locking. Risks: comments mention hardware quirks and unfair writer-starvable rwlocks; semantics differ materially between backends.
