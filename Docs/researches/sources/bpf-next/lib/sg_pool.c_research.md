# Research: sources/bpf-next/lib/sg_pool.c

Source group: `group-003982-01f7dcbc0e72`
Grouped report: `Docs/researches/groups/group-003982-01f7dcbc0e72_research.md`

## `sources/bpf-next/lib/sg_pool.c`
- Purpose: pre-sized mempool-backed allocator for scatterlist chunks used by chained SG tables in atomic contexts.
- Important symbols: `struct sg_pool`, static `sg_pools[]`, `sg_pool_index()`, `sg_alloc_table_chained()`, `sg_free_table_chained()`, and init-time `sg_pool_init()`.
- Dependencies/config: depends on `SG_CHUNK_SIZE` compile-time bounds, slab caches, mempools, and `__sg_alloc_table()/__sg_free_table()` from the scatterlist core.
- Integration role: specialized allocator path for callers that need predictable SG allocation under pressure, especially where `GFP_ATOMIC` matters.
- Risks: `nents_first_chunk` semantics are subtle, especially the special case where `<= 1` disables use of caller-provided first chunk. Pool sizing is compile-time constrained; mis-sized chunk expectations would break indexing or trigger `BUG_ON`.
- Study notes: read alongside `scatterlist.c`; this file is essentially an allocator policy wrapper around the generic SG chaining machinery.
