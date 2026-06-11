# Research: sources/bpf-next/arch/sparc/include/asm/cacheflush_32.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/cacheflush_32.h`
Purpose: SPARC32 cache/TLB flush API mapped onto `sparc32_cachetlb_ops`. Important symbols: macros like `flush_cache_all/mm/range/page`, `__flush_page_to_ram`, `flush_sig_insns`, DMA/page flush helpers, `flush_user_windows()`. Dependencies: `sparc32_cachetlb_ops` vtable, page/folio helpers. Integration role: abstracts per-implementation cache/TLB behavior behind runtime ops table. Risks/study notes: several operations degrade to whole-cache flushes; comments note some FIXME-style inefficiency for kmap-local paths.
