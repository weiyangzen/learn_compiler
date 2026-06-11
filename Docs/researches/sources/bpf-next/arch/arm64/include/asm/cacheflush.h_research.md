# Research: sources/bpf-next/arch/arm64/include/asm/cacheflush.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/cacheflush.h`
Purpose: declarations and light wrappers for arm64 I/D-cache maintenance APIs. Key symbols: `caches_clean_inval_pou`, `dcache_*`, `flush_icache_range()`, `flush_dcache_folio()`, `icache_inval_all_pou()`. Depends on arch cache.S implementations, KGDB state, CPU capability patching, and SMP IPI helpers; integrates with text patching, pagecache/user mapping coherency, and EFI capsule flushing. Risks/study: `flush_icache_range()` intentionally special-cases KGDB to avoid deadlock, so debugger paths differ from normal SMP behavior.
