# Research: sources/bpf-next/net/core/page_pool.c

Source group: `group-004050-cf5c8ec07820`
Grouped report: `Docs/researches/groups/group-004050-cf5c8ec07820_research.md`

## `sources/bpf-next/net/core/page_pool.c`
- Purpose: main implementation of the page-pool allocator, including DMA mapping, fast/slow allocation caches, direct recycling, fragment allocation, memory-provider integration, stats, and deferred destruction.
- Important symbols: creation/init via `page_pool_create[_percpu]()` and `page_pool_init()`; allocation via `page_pool_alloc_netmems()` / `page_pool_alloc_frag_netmem()`; recycling via `page_pool_put_unrefed_netmem()`, `page_pool_put_netmem_bulk()`, ring/cache helpers, and DMA sync helpers; lifetime handling via `page_pool_destroy()`, `page_pool_release()`, `page_pool_scrub()`, and deferred `page_pool_release_retry()`; memory-provider hooks hang off `pool->mp_ops`.
- Dependencies/config: compile-time `CONFIG_PAGE_POOL_STATS`, `CONFIG_DMA_NEED_SYNC`, `CONFIG_PAGE_POOL`; XArray for DMA indices; ptr_ring; page-pool/user glue in `page_pool_user.c`; netdev RX queue MP state for unreadable-netmem support.
- Integration role: central fast-path memory allocator for RX/XDP-like networking, with optional user-visible IDs/stats and optional external memory-provider backends.
- Risks: many correctness assumptions hinge on context (`in_softirq()`, PREEMPT_RT differences, NAPI ownership); DMA index tracking failures warn and fall back; shutdown is intentionally deferred when inflight pages remain, so driver bugs can stall pool destruction.
- Study notes: mentally split into four concerns: init/config, allocation, recycle/return, and teardown. The MP path is guarded by `page_pool_mem_providers` static key and is stricter than the normal page path.
