# Research: sources/bpf-next/arch/arm64/include/asm/page.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/page.h`
- Purpose: arm64 page-copy/clear APIs and page/folio-related helpers layered on top of `memory.h`.
- Key symbols/config: declares `copy_page()`, `clear_page()`, highpage helpers, `vma_alloc_zeroed_movable_folio()`, `tag_clear_highpages()`, `pgtable_t`, `pfn_is_map_memory()`, and `VMA_DATA_DEFAULT_FLAGS` with optional `VMA_MTE_ALLOWED_BIT`.
- Integration/risk/study: depends on `pgtable-types.h` then `memory.h`; study here is mostly about which helpers are arch-overridden and how MTE affects default VMA data flags.
