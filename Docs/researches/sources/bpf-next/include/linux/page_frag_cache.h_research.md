# Research: sources/bpf-next/include/linux/page_frag_cache.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/page_frag_cache.h`
- Fragment allocator front-end for splitting pages into smaller packet/buffer allocations.
- Important symbols/config: encoded-page bit layout (`PAGE_FRAG_CACHE_ORDER_MASK`, `PAGE_FRAG_CACHE_PFMEMALLOC_BIT`), `page_frag_cache_init()`, `page_frag_cache_is_pfmemalloc()`, drain APIs, and aligned allocation helpers.
- Dependencies/integration: used heavily in networking/storage fast paths via `struct page_frag_cache` from task/MM types.
- Risks/study notes: alignment API requires power-of-two `align` and warns otherwise. The encoded-page scheme packs order and pfmemalloc state into one word, so consumers must not treat it as a raw page pointer.
