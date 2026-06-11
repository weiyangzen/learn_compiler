# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/64/tlbflush-hash.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/tlbflush-hash.h`
Purpose: Hash-MMU TLB/hash flush batching and lazy MMU-mode helpers for 64-bit systems.

Important symbols/configuration: `PPC64_TLB_BATCH_NR`, `struct ppc64_tlb_batch`, per-CPU batch declaration, `arch_enter/flush/leave_lazy_mmu_mode`, flush APIs like `flush_hash_page`, `flush_hash_hugepage`, `hash__tlb_flush`.

Dependencies: Preemption control, per-CPU storage, radix mode checks.

Integration role: Provides batched deferred flush support for hash table invalidations and connects core mm gather flows to hash-specific flush machinery.

Risks: Lazy MMU mode disables preemption on hash path; callers must pair enter/leave correctly. Batch contents depend on `real_pte_t` interpretation from page-size-specific hash headers.

Study notes: Radix path exits early from these helpers, emphasizing how hash invalidation is more stateful.
