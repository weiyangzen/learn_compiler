# Research: sources/bpf-next/arch/parisc/include/asm/atomic.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/atomic.h`
Implements `atomic_t` and `atomic64_t` using IRQ-disabled hashed spinlocks instead of hardware atomics. Key pieces are `ATOMIC_HASH`, `__atomic_hash`, `_atomic_spin_lock_irqsave`, and the generated add/sub/bitwise APIs; the main risk is scalability and contention, especially on SMP, since correctness relies on lock hashing rather than LL/SC or CAS.
