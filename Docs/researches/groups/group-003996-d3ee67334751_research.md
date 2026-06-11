## `sources/bpf-next/mm/damon/paddr.c`
- Purpose: registers the `DAMON_OPS_PADDR` backend and implements physical-address monitoring plus DAMOS actions over folios/pages.
- Important symbols/config: `damon_pa_phys_addr()` / `damon_pa_core_addr()` convert between DAMON core units and physical bytes using `ctx->addr_unit`; `damon_pa_prepare_access_checks()` and `damon_pa_check_accesses()` drive sampling; `damon_pa_apply_scheme()` supports `PAGEOUT`, LRU priority/depriority, migrate, and `STAT`.
- Dependencies: folio/page primitives, reclaim/migration helpers, DAMON internals from `../internal.h` and `ops-common.h`, and DAMOS filter helpers.
- Integration role: this is the physical-memory execution backend used by higher-level modules such as reclaim/stat/sysfs when they choose `DAMON_OPS_PADDR`.
- Risks: access-check caching uses static state shared across calls; `scheme->last_applied` stores a raw folio pointer after `folio_put()`, so it is a heuristic dedupe marker rather than a lifetime-safe reference; pageout injects a temporary young filter, so behavior depends on filter ordering/default-reject rules.
- Study notes: follow `damon_pa_pageout()`, `damon_pa_de_activate()`, and `damon_pa_migrate()` together; they share the same folio scan/filter pattern and differ mainly in the terminal action.

## `sources/bpf-next/mm/damon/reclaim.c`
- Purpose: module-style DAMON-based page reclamation policy with tunable quotas, watermarks, filters, and module parameters.
- Important symbols/config: `enabled`, `commit_inputs`, `min_age`, `addr_unit`, `skip_anon`, `quota_mem_pressure_us`, `quota_autotune_feedback`; `damon_reclaim_new_scheme()` builds a cold-region `DAMOS_PAGEOUT` scheme; `damon_reclaim_turn()` starts/stops the worker.
- Dependencies: DAMON core/module helpers from `modules-common.h`, paddr context/target creation, quota goals, and module parameter infrastructure.
- Integration role: wraps one DAMON context/target pair and exposes a boot/runtime control surface via module params instead of sysfs.
- Risks: `commit_inputs` replays nearly all parameters into a fresh context and disables reclaim on invalid input; `addr_unit` must stay nonzero; `min_age` is converted by dividing with `aggr_interval`, so zero aggregation interval is explicitly rejected.
- Study notes: the main path is `damon_reclaim_apply_parameters()`; it shows exactly which parameters become context attrs, which become scheme knobs, and where defaults like “biggest System RAM” are chosen.

## `sources/bpf-next/mm/damon/stat.c`
- Purpose: lightweight DAMON consumer that turns monitoring results into coarse exported metrics such as estimated bandwidth and idle-time percentiles.
- Important symbols/config: module params `enabled`, `estimated_memory_bandwidth`, `memory_idle_ms_percentiles[101]`, and `aggr_interval_us`; `damon_stat_build_ctx()` hardcodes a paddr monitor with interval auto-tuning goal.
- Dependencies: DAMON core, system RAM walking, kernel sort helpers, and jiffies/timer helpers.
- Integration role: self-contained observer module; it starts a DAMON worker and periodically copies derived stats into module parameters for readers.
- Risks: region sorting assumes a single target and allocates one pointer array sized from that target; percentile computation depends on nonzero `total_sz`; stats refresh is throttled to every 5 seconds regardless of DAMON aggregation cadence.
- Study notes: `damon_stat_idletime()` encodes “hotter than idle” regions as negative values so the sorter places accessed regions before increasingly idle ones.

## `sources/bpf-next/mm/damon/sysfs-common.c`
- Purpose: shared sysfs plumbing for reusable DAMON kobject types, currently the unsigned-long range directory and the global sysfs mutex.
- Important symbols/config: `DEFINE_MUTEX(damon_sysfs_lock)`, `struct damon_sysfs_ul_range`, `damon_sysfs_ul_range_alloc()`, and `damon_sysfs_ul_range_ktype`.
- Dependencies: generic kobject/sysfs APIs and slab allocators.
- Integration role: foundational helper used by broader sysfs trees in `sysfs.c` and `sysfs-schemes.c`.
- Risks: range values are writable with no local min/max consistency validation; callers must validate semantics later.
- Study notes: this file establishes the recurring pattern used everywhere else: alloc struct, expose simple attributes, free via kobject release.

## `sources/bpf-next/mm/damon/sysfs-common.h`
- Purpose: shared declarations for DAMON sysfs objects, locking, and cross-file helper APIs.
- Important symbols/config: `damon_sysfs_lock`, `struct damon_sysfs_ul_range`, `struct damon_sysfs_schemes`, and exported helpers such as `damon_sysfs_add_schemes()` and `damos_sysfs_populate_region_dir()`.
- Dependencies: `linux/damon.h` and `linux/kobject.h`.
- Integration role: interface contract between the generic sysfs tree (`sysfs.c`) and scheme-specific sysfs implementation (`sysfs-schemes.c`).
- Risks: this header exposes opaque struct names like `damon_sysfs_scheme` without definitions here, so users must rely on the owning C files for layout/lifetime rules.
- Study notes: the function list reveals the control flow split: create sysfs objects first, then translate them into live DAMON contexts/schemes later.

## `sources/bpf-next/mm/damon/sysfs-schemes.c`
- Purpose: implements the scheme-oriented portion of the DAMON sysfs tree, including filters, quotas, watermarks, destinations, stats, and tried-region snapshots.
- Important symbols/config: `damon_sysfs_scheme`, `damon_sysfs_scheme_filter`, `damon_sysfs_quotas`, `damos_sysfs_quota_goal`, `damon_sysfs_mk_scheme()`, `damon_sysfs_add_schemes()`, and the string tables for action/filter/quota-goal names.
- Dependencies: DAMON/DAMOS scheme constructors, memcg iteration and path lookup, NUMA IDs, kobject/sysfs infrastructure, and the shared lock from `sysfs-common`.
- Integration role: converts mutable sysfs state into real `struct damos` objects and mirrors runtime stats/effective quotas/tried regions back into sysfs.
- Risks: `damos_sysfs_populate_region_dir()` increments `nr_regions` twice on successful add, so numbering/count tracking deserves scrutiny; `damon_sysfs_mk_scheme()` collapses validation errors into `NULL`, and `damon_sysfs_add_schemes()` then reports `-ENOMEM` for non-OOM failures; many writes only take `mutex_trylock`, so userspace can see `-EBUSY`.
- Study notes: read this in three passes: object tree construction, sysfs-to-DAMOS translation, then runtime back-propagation (`update_stats`, `update_effective_quotas`, `populate_region_dir`).

## `sources/bpf-next/mm/damon/sysfs.c`
- Purpose: top-level DAMON admin sysfs interface for configuring kdamonds, contexts, targets, attrs, schemes, and runtime commands.
- Important symbols/config: object hierarchy rooted at `/sys/kernel/mm/damon/admin`; `enum damon_sysfs_cmd` and `damon_sysfs_cmd_strs`; builders like `damon_sysfs_build_ctx()` / `damon_sysfs_apply_inputs()`; runtime commands via the `state` file.
- Dependencies: kobject/sysfs APIs, PID/task lookup, DAMON core start/stop/call APIs, plus scheme helpers from `sysfs-common.h` / `sysfs-schemes.c`.
- Integration role: this is the main structured userspace control plane for DAMON, including starting/stopping workers and syncing runtime stats back to files.
- Risks: only one context per kdamond is supported and enforced in multiple places; many sysfs mutations return `-EBUSY` on lock contention instead of blocking; some validation is deferred until commit/start, so invalid intermediate sysfs state can exist temporarily.
- Study notes: the key path is `state_store()` -> `damon_sysfs_handle_cmd()`; for configuration, `damon_sysfs_build_ctx()` shows how the nested sysfs tree becomes a live `damon_ctx`.

## `sources/bpf-next/mm/damon/tests/core-kunit.h`
- Purpose: KUnit coverage for DAMON core data structures, region management, attrs validation, scheme/quota/filter commit logic, and several scoring/filtering helpers.
- Important symbols/config: tests around `damon_new_region/target/ctx`, `damon_set_regions`, `damon_commit_ctx`, `damos_commit_*`, `damos_filter_match`, `damon_apply_min_nr_regions`, and `damos_set_filters_default_reject`.
- Dependencies: KUnit plus internal DAMON symbols, including direct access to globals like `damon_registered_ops` under lock.
- Integration role: executable specification for many internal invariants, especially commit/translation behavior used indirectly by sysfs and module consumers.
- Risks: tests intentionally rely on internal layout/state and sometimes mutate global registration state, so they are tightly coupled to implementation details.
- Study notes: the quota/filter/destination commit tests are especially useful for understanding how user-provided scheme state is copied and normalized.

## `sources/bpf-next/mm/damon/tests/sysfs-kunit.h`
- Purpose: minimal KUnit coverage for sysfs target translation into live DAMON targets.
- Important symbols/config: `damon_sysfs_test_add_targets()` exercises `damon_sysfs_targets_alloc()`, `damon_sysfs_target_alloc()`, and `damon_sysfs_add_targets()`.
- Dependencies: KUnit, PID lookup helpers, and sysfs-side object allocators from `sysfs.c`.
- Integration role: validates the bridge from sysfs target objects into `damon_ctx` targets, including PID-based targets.
- Risks: the test depends on finding any live PID in a numeric range, which makes it environment-sensitive.
- Study notes: coverage is narrow; it demonstrates translation mechanics, not broader sysfs command/state behavior.

## `sources/bpf-next/mm/damon/tests/vaddr-kunit.h`
- Purpose: KUnit coverage for virtual-address backend region derivation and region updates against changing three-region summaries.
- Important symbols/config: `__link_vmas()` builds a maple-tree-backed synthetic VMA layout; tests target `__damon_va_three_regions()` and `damon_set_regions()`.
- Dependencies: KUnit, maple tree APIs, VMA/MM structs, and vaddr backend helpers included in the same translation unit.
- Integration role: specifies the “three large regions split by two biggest gaps” model that underpins `vaddr.c`.
- Risks: tests are tightly bound to exact region update behavior and assume `DAMON_MIN_REGION_SZ` is overridden to `1` under test.
- Study notes: the four `damon_test_apply_three_regions*` cases are the clearest guide to how existing target regions are trimmed, removed, or recreated as mappings move.

## `sources/bpf-next/mm/damon/vaddr.c`
- Purpose: registers `DAMON_OPS_VADDR` and `DAMON_OPS_FVADDR`, implements virtual-address monitoring, address-space region derivation, access sampling, filtering, madvise-based actions, and migration/stat walks.
- Important symbols/config: `__damon_va_three_regions()`, `damon_va_init()` / `damon_va_update()`, `damon_va_prepare_access_checks()`, `damon_va_check_accesses()`, `damon_va_apply_scheme()`, and the MM walk ops for young/mkold/migrate/stat handling.
- Dependencies: MM/VMA walkers, page table helpers, hugepage/THP code, MMU notifier hooks, madvise syscall support, and DAMON internals.
- Integration role: primary backend for per-process or fixed virtual-range monitoring; scheme application here uses VM-aware page table walks rather than physical folio scans.
- Risks: several paths use raw `scheme->last_applied` folio pointers without holding references; access-check caching relies on static locals; migration destination selection depends on weights summing nonzero and uses a weighted-interleave-like mapping from file offset/address.
- Study notes: understand this file by separating three concerns: region modeling (`three_regions`), access-bit sampling (`mkold`/`young` walkers), and action execution (`madvise`, migrate, stat).

## `sources/bpf-next/mm/debug.c`
- Purpose: MM debugging support for dumping page/folio/VMA/MM state and exposing flag-name tables for tracing/debug output.
- Important symbols/config: `migrate_reason_names`, `pageflag_names`, `gfpflag_names`, `vmaflag_names`, `dump_page()`, `dump_vma()`, `dump_mm()`, `dump_vmg()`, and boot option parser `setup_vm_debug`.
- Dependencies: MM internals, trace event flag tables, migration/page-owner support, and optional config blocks such as `CONFIG_DEBUG_VM`, `CONFIG_MEMCG`, `CONFIG_MMU_NOTIFIER`.
- Integration role: shared diagnostic library used by other MM code paths when corruption/assertion/debug scenarios need rich state dumps.
- Risks: dump paths intentionally trade accuracy for observability in some races, e.g. reading pageblock/CMA-related state without zone lock.
- Study notes: `__dump_folio()` is the most information-dense function; it shows what the kernel considers the essential debug surface for folio/page state.

## `sources/bpf-next/mm/debug_page_alloc.c`
- Purpose: early boot controls for page-allocation debugging and guard pages.
- Important symbols/config: `_debug_pagealloc_enabled_early`, static keys `_debug_pagealloc_enabled` and `_debug_guardpage_enabled`, early params `debug_pagealloc` and `debug_guardpage_minorder`, and helpers `__set_page_guard()` / `__clear_page_guard()`.
- Dependencies: page allocator types/macros, early parameter parsing, page isolation helpers.
- Integration role: hooks allocator behavior at low level by marking small-order buddy pages as guard pages when configured.
- Risks: guard pages are only set below `debug_guardpage_minorder()`; invalid boot values are rejected but only log and continue.
- Study notes: this file is mostly policy toggles and state plumbing; the actual runtime behavior is concentrated in the two guard-page helpers.

## `sources/bpf-next/mm/debug_page_ref.c`
- Purpose: tracepoint-backed wrappers for page reference count debugging hooks.
- Important symbols/config: `__page_ref_set`, `__page_ref_mod`, `__page_ref_mod_and_test`, `__page_ref_mod_and_return`, `__page_ref_mod_unless`, `__page_ref_freeze`, `__page_ref_unfreeze`.
- Dependencies: `trace/events/page_ref.h` with `CREATE_TRACE_POINTS`, page structs, and tracepoint export machinery.
- Integration role: centralizes page-ref debug instrumentation so other MM code can call these helpers and emit standardized trace events.
- Risks: functionality is intentionally thin; behavior depends almost entirely on tracepoint consumers and build-time tracing configuration.
- Study notes: treat this as ABI-like instrumentation glue rather than algorithmic logic.
