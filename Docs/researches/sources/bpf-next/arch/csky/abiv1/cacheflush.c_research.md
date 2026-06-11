# Research: sources/bpf-next/arch/csky/abiv1/cacheflush.c

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv1/cacheflush.c`
- Purpose: ABI v1 cache/TLB maintenance for page/folio state and MMU updates.
- Key symbols: `flush_dcache_folio()`, `flush_dcache_page()`, `update_mmu_cache_range()`, `flush_cache_range()`, `PG_dcache_clean`.
- Dependencies/integration: uses global cache ops like `dcache_wbinv_all()` and `icache_inv_all()`, folio mapping state, TLB flush helpers.
- Risks: coarse global flushes are correct but expensive; aliasing and executable mapping handling are architecture-sensitive.
- Study notes: v1 largely falls back to whole-cache maintenance, unlike finer-grained v2 code.
