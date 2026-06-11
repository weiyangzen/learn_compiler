# Research: sources/bpf-next/arch/um/include/asm/pgtable.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/pgtable.h`
- Purpose: central UML page-table semantics.
- Important symbols: page-bit definitions, page protection macros, `set_pte()`, `set_ptes()`, TLB sync tracking via `um_tlb_mark_sync()`, swap-PTE encoding helpers, and `pte_*` accessors/mutators.
- Dependencies/integration: sits on top of `page.h`, `mmu.h`, and the 2-level or 4-level subheader; interacts directly with `tlbflush.h`.
- Risks/study notes: setting a PTE always adds `_PAGE_NEEDSYNC`, so mappings are lazily synchronized to host MM state; swap encoding also steals `_PAGE_SWP_EXCLUSIVE`, which matters for swap-path correctness.
