## `sources/bpf-next/mm/cma.c`
- Purpose: core Contiguous Memory Allocator implementation for reserving CMA regions at boot, activating them into bitmap-tracked allocators, allocating/releasing contiguous page ranges, and supporting multi-range CMA areas.
- Important symbols: global `cma_areas[]`/`cma_area_count`; area setup via `cma_new_area()`, `cma_init_reserved_mem()`, `cma_declare_contiguous_nid()`, `cma_declare_contiguous_multi()`; activation via `cma_activate_area()`/`cma_init_reserved_areas()`; runtime allocation via `cma_range_alloc()`, `__cma_alloc_frozen()`, `cma_alloc()`, `cma_release()`, `cma_reserve_early()`.
- Dependencies: early-boot `memblock` reservation/allocation APIs, pageblock/CMA page init helpers, `alloc_contig_frozen_range()` and `free_contig_frozen_range()` from compaction/migration, tracepoints, optional sysfs/debugfs accounting hooks from `cma.h`.
- Integration role: bridges boot-time physical reservation and runtime contiguous allocation; multi-range support is explicitly aimed at callers whose single allocation size is bounded by alignment but total reserved capacity may span holes.
- Risks: activation failure frees or retains reserved pages depending on `CMA_RESERVE_PAGES_ON_ERROR`; zone validation is strict because `alloc_contig_range()` requires same-zone PFNs; bitmap/accounting uses `available_count` under spinlock while actual migration happens under `alloc_mutex`, so failure paths must clear bitmaps correctly.
- Study notes: pay attention to `order_per_bit` granularity, `early_pfn` dual use before activation, alignment rules (`CMA_MIN_ALIGNMENT_BYTES`, size aligned to `1 << order_per_bit` pages), and the retry loop on `-EBUSY` in `cma_range_alloc()`.

## `sources/bpf-next/mm/cma.h`
- Purpose: private CMA mm-layer header defining internal CMA data structures and helper prototypes shared by CMA core/debugfs/sysfs code.
- Important symbols: `struct cma_memrange` with `base_pfn`, `count`, and union of pre-activation `early_pfn` vs post-activation `bitmap`; `struct cma` with counts, locks, ranges, flags, NUMA node, and optional debugfs/sysfs state; `enum cma_flags`; `cma_bitmap_maxno()`.
- Dependencies: kernel object/debugfs types behind `CONFIG_CMA_SYSFS` and `CONFIG_CMA_DEBUGFS`; public CMA API types from `<linux/cma.h>` are assumed.
- Integration role: establishes the ABI between `cma.c`, `cma_debug.c`, and `cma_sysfs.c`, especially the multi-range representation and optional instrumentation fields.
- Risks: the `early_pfn`/`bitmap` union makes lifecycle ordering important; users must not treat a range as activated until bitmaps exist. Conditional fields mean code must respect config guards.

## `sources/bpf-next/mm/cma_debug.c`
- Purpose: debugfs interface for inspecting and manually exercising CMA areas.
- Important symbols: read handlers for `count`, `used`, `maxchunk`; write handlers `alloc` and `free`; internal list `struct cma_mem` tracks allocations made through debugfs so they can be freed later.
- Dependencies: `debugfs`, CMA core APIs `cma_alloc()`/`cma_release()`, `cma_bitmap_maxno()`, and `CONFIG_CMA_DEBUGFS` fields (`mem_head`, `mem_head_lock`, `dfs_bitmap`) from `struct cma`.
- Integration role: exposes per-area directories under `/sys/kernel/debug/cma`, including per-range `base_pfn` and bitmap dumps, plus backward-compatible symlinks to range 0.
- Risks: partial free only works when `order_per_bit == 0`; otherwise it logs and leaves allocation tracked. This is a debugging tool, so writes can actively consume/release CMA memory and affect normal allocator behavior.
- Study notes: `cma_maxchunk_get()` computes largest contiguous free extent by scanning clear bitmap ranges; bitmap export is cast to `u32 *`, so it is a raw internal view rather than a stable user ABI.

## `sources/bpf-next/mm/cma_sysfs.c`
- Purpose: sysfs exposure of per-CMA-area allocation statistics and capacity.
- Important symbols: atomic accounting helpers `cma_sysfs_account_success_pages()`, `...fail_pages()`, `...release_pages()`; sysfs attributes `alloc_pages_success`, `alloc_pages_fail`, `release_pages_success`, `total_pages`, `available_pages`; init path `cma_sysfs_init()`.
- Dependencies: `struct cma_kobject` and `struct cma` sysfs fields from `cma.h`, global `mm_kobj`, standard kobject lifecycle.
- Integration role: creates `mm/cma/<area-name>/...` style metrics so runtime CMA behavior can be observed without debugfs.
- Risks: init error unwinds already-created kobjects, but per-area stats are only as accurate as call sites in CMA core; no locking around `available_count` reads, so visibility is snapshot-style rather than strongly synchronized.
- Study notes: release path frees the dynamically allocated `cma_kobject` via `cma_kobj_release()`, not directly in init failure branches.

## `sources/bpf-next/mm/compaction.c`
- Purpose: page compaction engine for reducing fragmentation, with code paths shared by generic compaction and CMA contiguous allocation support.
- Important symbols/config: `isolate_freepages_range()` is exported-style infrastructure CMA relies on for strict free-range isolation; migration/free scanners are implemented by `isolate_migratepages_block()`, `isolate_freepages_block()`, `compact_zone()`, `try_to_compact_pages()`, and background thread `kcompactd()`. Key policy knobs include `sysctl_compaction_proactiveness`, `sysctl_extfrag_threshold`, `compact_unevictable_allowed`.
- Dependencies: migration, LRU isolation, pageblock skip hints, tracepoints, sysctl/sysfs, NUMA/node state, and under `CONFIG_CMA` fallback/compatibility with `MIGRATE_CMA` pageblocks.
- Integration role: supplies the heavy lifting for CMA’s `alloc_contig_frozen_range()` path by isolating/migrating pages and ensuring strict free-page extraction from PFN ranges; also manages system-wide proactive and direct compaction.
- Risks: logic is highly stateful and concurrency-sensitive around `zone->lock`, lru locks, skip hints, deferred compaction counters, and async-vs-sync behavior. CMA-relevant strict isolation returns zero on any hole/non-free page, so contiguity requests can fail for small irregularities.
- Study notes: the visible CMA hooks are not a separate subsystem; they are embedded in generic compaction through `CONFIG_CMA`, `ALLOC_CMA`, `MIGRATE_CMA`, and strict page isolation semantics.

## `sources/bpf-next/mm/damon/Kconfig`
- Purpose: Kconfig menu defining the DAMON framework, its operation backends, sysfs interface, tests, and optional modules.
- Important configuration: root `CONFIG_DAMON`; backends `DAMON_VADDR`, `DAMON_PADDR`; control plane `DAMON_SYSFS`; modules `DAMON_RECLAIM`, `DAMON_LRU_SORT`, `DAMON_STAT`; multiple KUnit toggles; `DAMON_STAT_ENABLED_DEFAULT`.
- Dependencies: DAMON generally requires explicit enablement; address-space backends depend on `MMU` and select `PAGE_IDLE_FLAG`; sysfs interface depends on `SYSFS`; modules depend on `DAMON_PADDR`.
- Integration role: determines which DAMON source files from `mm/damon/Makefile` are built and whether optional tests/interfaces exist.
- Risks: some defaults are auto-enabled off `DAMON`, so enabling the framework pulls in more than just `core.o`; module features require physical-address monitoring support, not just the core.

## `sources/bpf-next/mm/damon/Makefile`
- Purpose: build map for DAMON core, backends, sysfs support, and optional modules.
- Important configuration: unconditional `core.o`; shared `ops-common.o` for both `DAMON_VADDR` and `DAMON_PADDR`; `modules-common.o` shared by reclaim/lru_sort/stat modules.
- Dependencies: directly mirrors Kconfig symbols and reveals source-level composition boundaries.
- Integration role: shows the subsystem split between generic core, operation backends, user interfaces, and policy modules.
- Study notes: `ops-common.o` being linked into both vaddr and paddr backends signals common folio-aging/filter/migration helpers rather than backend ownership of those primitives.

## `sources/bpf-next/mm/damon/core.c`
- Purpose: main DAMON framework implementation: context/target/region lifecycle, operations registration, scheme/quota/filter management, runtime commit/update paths, and the `kdamond` worker loop.
- Important symbols: ops registry via `damon_register_ops()`/`damon_select_ops()`; constructors/destructors for regions, targets, schemes, filters, quota goals, contexts; live reconfiguration via `damon_commit_ctx()`; control APIs `damon_start()`, `damon_stop()`, `damon_call()`, `damos_walk()`; worker internals `kdamond_fn()`, region merge/split logic, quota tuning, watermark gating.
- Dependencies: kernel threads, completions, lists, tracing, memory accounting/PSI/NUMA helpers, backend callbacks in `ctx->ops`, and KUnit inclusion at file end. Many semantics depend on public `linux/damon.h` types/macros not shown here.
- Integration role: provides the generic engine that backends populate and policy modules configure. It separates core filters from ops-handled filters, manages scheduling of schemes by sample/aggregation intervals, and handles exclusive vs shared running contexts.
- Risks: many mutating operations assume “safe contexts” on the worker thread; `maybe_corrupted` is used as a guard during live commits. Partial failure in `damos_commit_dests()` explicitly leaves destination schemes only safe to destroy, not reuse. Region splitting/merging and live attr conversion are correctness-sensitive.
- Study notes: key concepts are `sample_interval`/`aggr_interval`, `nr_accesses` vs `nr_accesses_bp`, `age`, quota `esz`, watermark activation, and the way `damon_call()` is used to serialize online updates onto `kdamond`.

## `sources/bpf-next/mm/damon/lru_sort.c`
- Purpose: policy module implementing DAMON-based LRU prioritization/deprioritization of hot/cold memory regions.
- Important symbols/configuration: module params for `enabled`, `commit_inputs`, `active_mem_bp`, `autotune_monitoring_intervals`, `filter_young_pages`, `hot_thres_access_freq`, `cold_min_age`, quota/watermark/monitoring attributes, monitor region bounds, and `addr_unit`; scheme builders `damon_lru_sort_new_hot_scheme()` / `...cold_scheme()`.
- Dependencies: DAMON core APIs, `modules-common.h` parameter macros, physical-address context helper `damon_modules_new_paddr_ctx_target()`, and backend support for actions such as `DAMOS_LRU_PRIO` / `DAMOS_LRU_DEPRIO`.
- Integration role: builds one DAMON context with two schemes, commits parameters into the live context, and uses a repeating `damon_call_control` to both refresh exported stats and apply deferred parameter commits while running.
- Risks: parameter validation is thin outside `damon_set_attrs()` and `addr_unit`; invalid runtime reconfiguration disables behavior. Thresholds are transformed into `nr_accesses` / age units based on current aggregation interval, so tuning changes semantics.
- Study notes: the module is mostly orchestration; actual monitoring and scheme application live in DAMON core/backends. `enabled` is stateful and routed through `damon_lru_sort_turn()` rather than directly toggling a flag.

## `sources/bpf-next/mm/damon/modules-common.c`
- Purpose: small helper for DAMON policy modules that need a standard physical-address monitoring context and target.
- Important symbols: `damon_modules_new_paddr_ctx_target()`.
- Dependencies: DAMON core constructors and `damon_select_ops(ctx, DAMON_OPS_PADDR)`.
- Integration role: removes repeated boilerplate from modules like `lru_sort.c`.
- Risks: fails with `-EINVAL` if the PADDR ops were not registered, so modules depend on backend availability, not just `CONFIG_DAMON`.

## `sources/bpf-next/mm/damon/modules-common.h`
- Purpose: shared module-parameter macro definitions and helper declaration for DAMON policy modules.
- Important symbols: parameter bundle macros for monitoring attrs, quota values, watermarks, and stats; declaration of `damon_modules_new_paddr_ctx_target()`.
- Dependencies: `module_param*` infrastructure and the exact field names of DAMON structs passed into the macros.
- Integration role: standardizes module parameter exposure patterns across DAMON modules.
- Risks: macro use directly exports internal struct fields as module params, so field naming/layout changes would ripple into module code.

## `sources/bpf-next/mm/damon/ops-common.c`
- Purpose: common backend helpers for DAMON operations, especially folio aging/youngness checks, scoring, ops-level filters, and folio migration.
- Important symbols: `damon_get_folio()`, `damon_ptep_mkold()`, `damon_pmdp_mkold()`, `damon_folio_mkold()`, `damon_folio_young()`, scoring helpers `damon_hot_score()` / `damon_cold_score()`, ops filter matcher `damos_folio_filter_match()`, NUMA migration helper `damon_migrate_pages()`.
- Dependencies: page table walking, rmap walks, MMU notifier aging, page-idle bits, folio/LRU APIs, migration APIs, memcg and NUMA infrastructure.
- Integration role: backend-neutral primitives reused by DAMON address-space implementations and policy actions. It converts DAMOS filters like `YOUNG`, `MEMCG`, `HUGEPAGE_SIZE`, `UNMAPPED` into concrete folio checks.
- Risks: many checks are opportunistic (`folio_trylock`, lockless presence/young tests), so failures may degrade monitoring fidelity rather than hard-fail. Migration ignores cpuset/mempolicy and uses aggressive NOWAIT-style allocation on target nodes.
- Study notes: `damon_folio_young()` and `damon_folio_mkold()` are central for access sampling; scoring mixes access frequency and age into a normalized `DAMOS_MAX_SCORE` space used by quota heuristics.

## `sources/bpf-next/mm/damon/ops-common.h`
- Purpose: declarations for shared DAMON ops helpers implemented in `ops-common.c`.
- Important symbols: folio acquisition/aging helpers, hot/cold scoring functions, ops-filter matcher, migration helper, and `damos_ops_has_filter()`.
- Dependencies: public DAMON types from `<linux/damon.h>`.
- Integration role: narrow interface used by backend implementations and modules needing shared DAMON MM helpers.
- Study notes: this header is intentionally small; most semantics live in the implementation and the public DAMON type definitions outside the prompt.
