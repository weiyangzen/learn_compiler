# Research: sources/bpf-next/arch/sparc/mm/tlb.c

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/mm/tlb.c`
Purpose: sparc64 TLB batching and lazy MMU mode support. Important symbols: per-CPU `tlb_batch`, `flush_tlb_pending()`, `arch_enter/flush/leave_lazy_mmu_mode()`, `tlb_batch_add[_one]()`, plus THP helpers `set_pmd_at()`, `pmdp_invalidate()`, and pgtable deposit/withdraw logic. Dependencies/integration: cooperates with TSB flushing (`flush_tsb_user*`), hardware flush backends (`global_flush_tlb_page`, `__flush_tlb_pending`, `smp_flush_tlb_pending`), MMU context state, and THP accounting in `mm->context`. Risks/study notes: batching correctness depends on mm/hugepage-shift homogeneity; dirty-file-page alias handling before TLB flush is architecture-specific and easy to miss when tracing page invalidation.
