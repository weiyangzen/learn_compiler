# Research: sources/bpf-next/mm/page_frag_cache.c

Source group: `group-004013-a61a5a544070`
Grouped report: `Docs/researches/groups/group-004013-a61a5a544070_research.md`

## `sources/bpf-next/mm/page_frag_cache.c`

Purpose: small fragment allocator that carves multiple refcounted suballocations from an order-0 or higher-order page, mainly for networking buffers.

Important symbols/configuration:
- `encoded_page_create` packs base virtual address, allocation order, and `pfmemalloc` state into `page_frag_cache::encoded_page`.
- `__page_frag_cache_refill` tries a higher-order allocation first when `PAGE_SIZE < PAGE_FRAG_CACHE_MAX_SIZE`, with restrained GFP flags, then falls back to order-0.
- Allocation API is `__page_frag_alloc_align`; free/drain APIs are `page_frag_free`, `page_frag_cache_drain`, `__page_frag_cache_drain`.
- The cache tracks `pagecnt_bias` and `offset` rather than refcounting each fragment individually at allocation time.

Dependencies/integration:
- Built on the page allocator (`__alloc_pages`, `free_frozen_pages`), page refcounting, NUMA local memory selection (`numa_mem_id()`), and compound-order awareness.
- Intended for networking consumers needing cheap aligned subpage allocations from shared backing pages.

Risks:
- Fragment accounting is nontrivial: `pagecnt_bias` must stay consistent with page refcount manipulations, or pages can leak or free prematurely.
- Large fragment requests can fail even when the cache holds a smaller page; the code deliberately returns `NULL` instead of discarding the cached page under pressure.
- `pfmemalloc` pages are explicitly not recycled in the cache after exhaustion; they are freed and replaced to avoid inappropriate reuse.

Study notes:
- The main trick is the encoded-page word plus bias-based refcount amortization.
- Read `__page_frag_alloc_align` carefully: refill, ref bump, wraparound to a new page, and final fragment carve are all in one path.
