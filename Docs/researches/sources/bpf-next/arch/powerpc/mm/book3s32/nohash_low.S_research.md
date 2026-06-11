# Research: sources/bpf-next/arch/powerpc/mm/book3s32/nohash_low.S

Source group: `group-000835-bf73ab2f7aa5`
Grouped report: `Docs/researches/groups/group-000835-bf73ab2f7aa5_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s32/nohash_low.S`
Provides low-level TLB invalidation for non-hash 32-bit Book3S/603-style MMUs: `_tlbie` for one entry and `_tlbia` for full flush. SMP builds still serialize on `mmu_hash_lock`, temporarily disable interrupts and data translation, perform `tlbie`, then `TLBSYNC` before unlocking. Integration is minimal but important: even “nohash” paths share the same global lock, so lock misuse elsewhere can stall all invalidations.
