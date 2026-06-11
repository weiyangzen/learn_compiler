# Research: sources/bpf-next/include/trace/events/kmem.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/kmem.h`
- Purpose: traces slab/kmalloc allocation/freeing, page allocator activity, zone watermarks/reserves, and RSS stats.
- Important symbols: allocator events (`kmem_cache_alloc`, `kmalloc`, `kfree`, `kmem_cache_free`), page events (`mm_page_alloc/free/...`), zone setup events, and `rss_stat` with hashed `mm_id`.
- Dependencies/integration: depends on `mmflags.h` helpers for GFP/page/vma flag decoding and many MM internals (`page_to_pfn`, `percpu_counter_sum_positive`, `current->mm`).
- Risk/study note: `rss_stat` hashes `mm_struct *` for privacy/stability rather than exposing pointers; many counters are sampled snapshots and can lag transiently.
