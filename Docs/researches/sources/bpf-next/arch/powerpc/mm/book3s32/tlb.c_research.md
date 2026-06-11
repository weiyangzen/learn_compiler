# Research: sources/bpf-next/arch/powerpc/mm/book3s32/tlb.c

Source group: `group-000835-bf73ab2f7aa5`
Grouped report: `Docs/researches/groups/group-000835-bf73ab2f7aa5_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s32/tlb.c`
Wraps high-level 32-bit hash TLB flushing around the assembly `flush_hash_pages()` primitive. `hash__flush_range()`, `hash__flush_tlb_mm()`, `hash__flush_tlb_page()`, and `hash__flush_gather()` walk PMDs/VMAs, derive the page count, and invalidate corresponding HPTEs for user or kernel mappings. Dependencies are `pmd_off()`, `pmd_val()`, `mm->context.id`, and `flush_hash_pages`; risk is linear VMA/page-table walking cost for large flushes, especially for full-mm teardown.
