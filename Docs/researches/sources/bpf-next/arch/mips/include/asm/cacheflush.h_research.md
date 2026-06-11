# Research: sources/bpf-next/arch/mips/include/asm/cacheflush.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/cacheflush.h`
Purpose: public interface for MIPS cache-flush operations and dcache-dirty page tracking. Key symbols: `PG_dcache_dirty`, `flush_cache_*` function pointers, `flush_dcache_folio/page`, `flush_anon_page`, `flush_icache_range`, `copy_to_user_page`, `flush_kernel_vmap_range()`. Dependencies/integration: most operations are late-bound function pointers initialized by cache code; helpers branch on aliasing and I-cache/D-cache coherency CPU flags. Risks/study: semantics depend heavily on CPU features and platform cache initialization; dirty-folio tracking is architecture-private state in page flags.
