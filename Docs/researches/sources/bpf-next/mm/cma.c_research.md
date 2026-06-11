# Research: sources/bpf-next/mm/cma.c

Source group: `group-003995-03defbe6d5d1`
Grouped report: `Docs/researches/groups/group-003995-03defbe6d5d1_research.md`

## `sources/bpf-next/mm/cma.c`
- Purpose: core Contiguous Memory Allocator implementation for reserving CMA regions at boot, activating them into bitmap-tracked allocators, allocating/releasing contiguous page ranges, and supporting multi-range CMA areas.
- Important symbols: global `cma_areas[]`/`cma_area_count`; area setup via `cma_new_area()`, `cma_init_reserved_mem()`, `cma_declare_contiguous_nid()`, `cma_declare_contiguous_multi()`; activation via `cma_activate_area()`/`cma_init_reserved_areas()`; runtime allocation via `cma_range_alloc()`, `__cma_alloc_frozen()`, `cma_alloc()`, `cma_release()`, `cma_reserve_early()`.
- Dependencies: early-boot `memblock` reservation/allocation APIs, pageblock/CMA page init helpers, `alloc_contig_frozen_range()` and `free_contig_frozen_range()` from compaction/migration, tracepoints, optional sysfs/debugfs accounting hooks from `cma.h`.
- Integration role: bridges boot-time physical reservation and runtime contiguous allocation; multi-range support is explicitly aimed at callers whose single allocation size is bounded by alignment but total reserved capacity may span holes.
- Risks: activation failure frees or retains reserved pages depending on `CMA_RESERVE_PAGES_ON_ERROR`; zone validation is strict because `alloc_contig_range()` requires same-zone PFNs; bitmap/accounting uses `available_count` under spinlock while actual migration happens under `alloc_mutex`, so failure paths must clear bitmaps correctly.
- Study notes: pay attention to `order_per_bit` granularity, `early_pfn` dual use before activation, alignment rules (`CMA_MIN_ALIGNMENT_BYTES`, size aligned to `1 << order_per_bit` pages), and the retry loop on `-EBUSY` in `cma_range_alloc()`.
