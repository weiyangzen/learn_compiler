# Research: sources/bpf-next/arch/um/include/asm/tlbflush.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/tlbflush.h`
- Purpose: defines UML TLB-flush semantics as deferred host `mmap/munmap` synchronization.
- Important symbols: `um_tlb_sync()`, `flush_tlb_all()`, `flush_tlb_mm()`, inline `flush_tlb_page()`, `flush_tlb_range()`, `flush_tlb_kernel_range()`.
- Dependencies/integration: paired with `_PAGE_NEEDSYNC`/`um_tlb_mark_sync()` in page-table code.
- Risks/study notes: kernel-range flushes are forced immediately, while user-space changes are accumulated for later sync; that split is central to UML MM behavior.
