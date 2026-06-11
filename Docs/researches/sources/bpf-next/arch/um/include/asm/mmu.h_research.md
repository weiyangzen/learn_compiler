# Research: sources/bpf-next/arch/um/include/asm/mmu.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/mmu.h`
- Purpose: defines UML `mm_context_t`.
- Important symbols: `struct mm_context` with `mm_id`, `turnstile`, process list node, and TLB-sync range tracking plus `INIT_MM_CONTEXT`.
- Dependencies/integration: used by MM/TLB code and SKAS address-space management.
- Risks/study notes: deferred TLB sync bookkeeping is built into the MM context, so page-table update code depends on these fields being initialized.
