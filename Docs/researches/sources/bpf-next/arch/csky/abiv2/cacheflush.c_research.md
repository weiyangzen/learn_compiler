# Research: sources/bpf-next/arch/csky/abiv2/cacheflush.c

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv2/cacheflush.c`
- Purpose: ABI v2 cache/TLB maintenance with per-page and per-mm icache tracking.
- Key symbols: `update_mmu_cache_range()`, `flush_icache_deferred()`, `flush_icache_mm_range()`, `mm->context.icache_stale_mask`.
- Dependencies/integration: uses `kmap_local_folio`, per-mm CPU masks, SMP calls, and local/remote icache invalidation.
- Risks: concurrency and ordering matter; comments call out barrier pairing between writers and deferred flushers.
- Study notes: much more granular than v1 and tied to `mm_context_t` state.
