# Research: sources/bpf-next/arch/s390/mm/pgtable.c

Source group: `group-000874-26baff038071`
Grouped report: `Docs/researches/groups/group-000874-26baff038071_research.md`

## `sources/bpf-next/arch/s390/mm/pgtable.c`
- Purpose: s390 page-table mutation helpers with architecture-specific TLB invalidation semantics for PTE/PMD/PUD exchanges, lazy invalidation, RDP optimization, and THP deposit/withdraw support.
- Important symbols: `ptep_flush_direct()/lazy()`, `ptep_xchg_direct()/lazy()`, `ptep_reset_dat_prot()`, `pmdp_xchg_*`, `pudp_xchg_direct()`, `pgtable_trans_huge_deposit()/withdraw()`.
- Dependencies/config: uses machine TLB features (`machine_has_tlb_guest`, `cpu_has_tlb_lc`), guest ASCE state in `mm->context`, and THP config.
- Integration role: arch implementation for generic MM operations that need to invalidate or lazily invalidate translations in native and guest-assisted environments.
- Risks: local-vs-global invalidation decision depends on cpu attach masks and gmap ASCE state; mistakes here would cause stale translations. `ptep_reset_dat_prot()` is only safe when HW-visible bits differ solely in protection state.
- Study notes: lazy flush marks entries invalid in software and sets `mm->context.flush_mm`, deferring broader flush behavior. THP withdraw writes two `_PAGE_INVALID` entries into the withdrawn pgtable object.
