# Research: sources/bpf-next/arch/parisc/lib/bitops.c

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/lib/bitops.c`
- Purpose: out-of-line atomic exchange and compare-exchange primitives for PA-RISC, implemented with hashed spinlocks rather than lock-free ISA instructions.
- Important symbols/deps: `__atomic_hash[ATOMIC_HASH_SIZE]` under `CONFIG_SMP`, `__xchg64`, `__xchg32`, `__xchg8`, and generated `__cmpxchg_u64/u32/u16/u8` using `_atomic_spin_lock_irqsave` and `_atomic_spin_unlock_irqrestore`. Risk/study notes: atomicity is serialized via external lock hashing, so performance/scalability depends on hash distribution; comments flag sign-extension ambiguity in `__xchg32/__xchg8`.
