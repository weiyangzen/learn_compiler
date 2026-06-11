# Research: sources/bpf-next/arch/powerpc/mm/nohash/tlb.c

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/nohash/tlb.c`
Contains generic nohash TLB flush APIs plus MMU page-size tables for some platforms. It defines `mmu_psize_defs` for e500 and 8xx, local flush operations (`local_flush_tlb_mm()`, `__local_flush_tlb_page()`), SMP broadcast/IPI flushes (`flush_tlb_mm()`, `__flush_tlb_page()`), kernel-range flushing, and a simple range policy that upgrades most range invalidations to full-mm flushes.

Dependencies are low-level invalidation primitives from assembly (`_tlbil_pid`, `_tlbil_va`, `_tlbivax_bcast`), per-mm CPU masks, hugetlb hooks, and MMU feature flags. Integration-wise this is the shared invalidation layer for all nohash backends and also exports per-CPU `next_tlbcam_idx` for e500 hugepage preload. Risks: full-mm fallback for range invalidation is conservative but expensive, PID snapshots are explicitly racy but tolerated, and kernel-range flush on SMP invalidates PID 0 globally rather than tracking subranges.
