# Research: sources/bpf-next/arch/powerpc/include/asm/cacheflush.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/cacheflush.h`
Purpose: powerpc cache flush API, including dcache cleanliness tracking for pages/folios and explicit cache range maintenance helpers. It provides the arch hooks used by generic MM and exec paths.
Key symbols/config: `PG_dcache_clean`, Book3S64 `flush_cache_vmap()` with `ptesync`, `flush_dcache_folio/page`, `flush_icache_range`, `flush_icache_user_page`, `flush_dcache_range`, `clean_dcache_range`, `invalidate_dcache_range`, `flush_instruction_cache`.
Integration/risk/study: Coherency behavior depends on `CPU_FTR_COHERENT_ICACHE`; non-coherent systems rely on the page flag and later instruction-cache flushes. The Book3S64 `ptesync` placement is explicitly a workaround and worth tracing when studying spurious-fault behavior after vmalloc mappings.
