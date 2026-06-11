# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/32/tlbflush.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/32/tlbflush.h`
Purpose: TLB flush API for 32-bit classic hash-MMU CPUs, abstracting hash-table-backed and no-hash cases.

Important symbols/configuration: `hash__flush_tlb_mm/page/range/gather`, `_tlbie`, `_tlbia`, inline `flush_tlb_*`, `local_flush_*`.

Dependencies: `mmu_has_feature(MMU_FTR_HPTE_TABLE)` decides whether to use hash-aware flushes or raw TLB invalidations.

Integration role: MM/TLB backend used by page-table update code and gather teardown.

Risks: Semantics differ materially between hash-table and 603/no-hash paths; `_tlbie` on UP includes `sync`, SMP version is external.

Study notes: Small wrapper layer around lower-level invalidation mechanisms.
