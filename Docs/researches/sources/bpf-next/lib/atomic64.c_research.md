# Research: sources/bpf-next/lib/atomic64.c

Source group: `group-003957-323807b0831a`
Grouped report: `Docs/researches/groups/group-003957-323807b0831a_research.md`

## `sources/bpf-next/lib/atomic64.c`
- Purpose: generic `atomic64_t` implementation for architectures lacking native 64-bit atomics, using a small hashed lock array.
- Important symbols: `lock_addr()` hashes object address to one of `NR_LOCKS` cacheline-padded spinlocks; macro families generate `generic_atomic64_{add,sub,and,or,xor}` plus return/fetch variants; bespoke helpers implement `dec_if_positive`, `cmpxchg`, `xchg`, `fetch_add_unless`.
- Dependencies/config: relies on `arch_spinlock_t`, `local_irq_save/restore`, `L1_CACHE_SHIFT/BYTES`, and exported symbols consumed by generic atomic APIs/arch glue.
- Integration role: provides ABI-compatible atomic64 semantics on low-end or 32-bit platforms without wide atomic instructions.
- Risks: lock hashing means unrelated atomics can contend; semantics rely on IRQ disabling plus spinlock, so latency is higher than native atomics.
- Study notes: macro expansion is the main structure; compare return vs fetch variants to see the API contract.
