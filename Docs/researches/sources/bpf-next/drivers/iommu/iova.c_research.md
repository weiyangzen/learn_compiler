# Research: sources/bpf-next/drivers/iommu/iova.c

Source group: `group-002054-acea5ef15cdd`
Grouped report: `Docs/researches/groups/group-002054-acea5ef15cdd_research.md`

## `sources/bpf-next/drivers/iommu/iova.c`
- Purpose: generic IOVA allocator for IOMMU domains. It tracks allocated/reserved PFN ranges in an rbtree and adds a fast per-CPU magazine cache for small power-of-two allocations.
- Important symbols: `init_iova_domain()` seeds the rbtree with the `IOVA_ANCHOR`; `alloc_iova()/free_iova()/find_iova()` are the core range APIs; `alloc_iova_fast()/free_iova_fast()` layer the range cache on top; `reserve_iova()` inserts protected ranges; `iova_cache_get()/put()` manage global slab/cpuhp state.
- Allocation algorithm: `__alloc_and_insert_iova_range()` walks the rbtree top-down from a cached node, fitting `[pfn_lo, pfn_hi]` below `limit_pfn`; `cached_node`, `cached32_node`, and `max32_alloc_size` are heuristics to reduce search cost and short-circuit impossible 32-bit allocations.
- Cache design: `struct iova_rcache` holds per-order caches up to `IOVA_RANGE_CACHE_MAX_SIZE`; each per-CPU cache has `loaded` and `prev` magazines, plus a global depot drained by delayed work. Cache entries store starting PFNs only; the actual `struct iova` still exists in the rbtree until magazine draining removes it.
- Dependencies/integration: depends on `struct iova_domain`/helpers from `<linux/iova.h>`, Linux rbtree APIs, percpu allocation, CPU hotplug, delayed work, and slab caches. It is shared infrastructure used by architecture/device-specific IOMMU drivers.
- Risks: cache logic assumes freed ranges returned to cache are power-of-two sized, hence `alloc_iova_fast()` rounds cacheable small sizes up. There is subtle lock layering across rbtree lock, per-CPU cache locks, and depot locks. `reserve_iova()` only merges forward overlap in the observed walk and is sensitive to tree ordering assumptions.
- Study notes: pay attention to the invariant that cached PFNs remain represented in the rbtree until magazine reclamation. `free_iova_fast()` does not immediately erase from the tree on cache insert success; reclamation happens later via `iova_magazine_free_pfns()`.
