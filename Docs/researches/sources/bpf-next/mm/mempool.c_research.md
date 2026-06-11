# Research: sources/bpf-next/mm/mempool.c

Source group: `group-004009-d72019666813`
Grouped report: `Docs/researches/groups/group-004009-d72019666813_research.md`

## `sources/bpf-next/mm/mempool.c`
- Purpose: guaranteed-reserve memory pool implementation for deadlock-resistant allocations under memory pressure, with support for single and bulk allocation/free, dynamic resizing, common slab/kmalloc/page backends, and fault-injection/debug instrumentation.
- Important symbols/configuration: `mempool_init_node()`, `mempool_alloc_noprof()`, `mempool_alloc_bulk_noprof()`, `mempool_free_bulk()`, and `mempool_resize()` are the core APIs; `fail_mempool_alloc` and `fail_mempool_alloc_bulk` provide debugfs-triggered fault injection; `CONFIG_SLUB_DEBUG_ON` enables poison checking, while KASAN-specific poison/unpoison helpers guard sanitizer metadata.
- Dependencies: relies on slab/page allocators, wait queues plus spinlocks for reserve management, fault-injection framework, KASAN/kmemleak hooks, and backend callback pairs (`alloc_fn`, `free_fn`) such as `mempool_alloc_slab`, `mempool_kmalloc`, and `mempool_alloc_pages`.
- Integration role: gives subsystems a reserve-first fallback mechanism when normal allocation fails, especially in reclaim-sensitive or IO paths; bulk helpers optimize multi-element consumers while preserving the same reserve semantics.
- Risks: reserve accounting is subtle around `curr_nr`, zero-minimum pools, and memory-ordering (`smp_wmb`/`smp_rmb`) between alloc/free; `mempool_resize()` explicitly allows concurrency with alloc/free but not destruction; callers must not request `__GFP_ZERO` from `mempool_alloc_noprof()`, and bulk requests larger than `min_nr` are warned as questionable.
- Study notes: understand `mempool_adjust_gfp()` first, because the API intentionally strips emergency-reserve/retry behavior before dipping into the pool; `mempool_alloc_from_pool()` is the central slow path; debug poisoning logic is worth reading if studying allocator corruption detection.
