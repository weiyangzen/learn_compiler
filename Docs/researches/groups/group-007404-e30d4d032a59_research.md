## `sources/mold/third-party/tbb/include/oneapi/tbb/parallel_reduce.h`
Implements `parallel_reduce` and `parallel_deterministic_reduce` over TBB tasks. Core machinery is `start_reduce`, `start_deterministic_reduce`, and per-join tree nodes (`reduction_tree_node`, `deterministic_reduction_tree_node`), with `lambda_reduce_body` adapting lambda-based APIs to the body concept. It depends on `detail/_task.h`, `partitioner.h`, `task_group.h`, `profiling.h`, allocator helpers, and `fold_tree`/`tree_node` from `partitioner.h`. Integration role: header-only front-end for parallel reductions, selecting partitioner behavior and cancellation context; deterministic mode gives stable join order by materializing the right body eagerly. Risks/study notes: body split/join must be thread-safe; right-child “zombie” body construction uses placement new plus parent refcount/acquire ordering, so lifetime/memory-order correctness is central; cancellation suppresses joins.

## `sources/mold/third-party/tbb/include/oneapi/tbb/parallel_scan.h`
Implements two-phase prefix scan with `pre_scan_tag`/`final_scan_tag`. Main task graph pieces are `start_scan`, `sum_node`, `final_sum`, and `finish_scan`; `lambda_scan_body` wraps lambda-style scan/reverse-join APIs. Depends on task runtime, `partitioner.h`, `blocked_range.h`, `task_group.h`, and profiling hooks. Integration role: constructs a pass-1 tree to accumulate prefixes, then replays final scan using stored partial sums. Risks/study notes: logic around stolen right children creates “right zombie” bodies and switches from final to pre-scan; correctness depends on refcounts, parent release protocol, and body methods `reverse_join`/`assign` having the required semantics.

## `sources/mold/third-party/tbb/include/oneapi/tbb/parallel_sort.h`
Provides `parallel_sort` using a quicksort-style range for large inputs and `std::sort` for small ones. Important symbols are `quick_sort_range`, `quick_sort_pretest_body`, `quick_sort_body`, `parallel_quick_sort`, and concept checks for comparator/iterator/value movability. Depends on `parallel_for.h`, `blocked_range.h`, profiling, and STL algorithms/iterators. Integration role: parallelizes partitioning via `parallel_for`, with a pretest that avoids sorting already sorted input unless disorder is detected and cancellation triggers actual quicksort. Risks/study notes: comparator must model strict weak ordering in practice; partition code uses median heuristics and unchecked comparator quality, so bad comparators can violate assertions or partition invariants.

## `sources/mold/third-party/tbb/include/oneapi/tbb/partitioner.h`
Defines partitioner policies shared by `parallel_for`, `parallel_reduce`, `parallel_scan`, etc. Key pieces are `tree_node`/`wait_node`, `fold_tree`, `range_vector`, base CRTP partition machinery (`partition_type_base`, `adaptive_mode`, `proportional_mode`, `linear_affinity_mode`, `dynamic_grainsize_mode`), concrete partition types, and public partitioner classes (`simple_partitioner`, `auto_partitioner`, `static_partitioner`, `affinity_partitioner`). Depends on task internals, small-object allocation, task arenas, cache-aligned allocation, and range concepts. Integration role: encapsulates range splitting, affinity, steal feedback, and demand-based rebalancing. Risks/study notes: many algorithms rely on subtle `my_divisor`/`my_max_depth` invariants; affinity storage is arena-size sensitive; `fold_tree` is core join/lifetime logic for reduce-family algorithms.

## `sources/mold/third-party/tbb/include/oneapi/tbb/profiling.h`
Declares instrumentation-facing enums/types and thin wrappers around runtime ITT hooks. Important symbols: `string_resource_index`, `itt_relation`, `notify_type`, `itt_domain_enum`, exported `r1::*` ITT functions, inline wrappers like `create_itt_sync`, `call_itt_notify`, and optional `profiling::event`. Depends on `_config.h`, `_string_resource.h`, platform wchar conversion, and runtime exports. Integration role: gives the rest of oneTBB a uniform profiling API that compiles away when profiling is disabled. Risks/study notes: Windows paths allocate temporary wide strings; behavior varies significantly with `TBB_USE_PROFILING_TOOLS` and level `== 2`.

## `sources/mold/third-party/tbb/include/oneapi/tbb/queuing_mutex.h`
Implements a fair FIFO mutex with per-thread local spinning. Main API is `queuing_mutex` and nested `scoped_lock`; state is an atomic tail pointer and per-lock-node `m_next`/`m_going`. Depends on mutex helpers, assertions, spin-wait utilities, and profiling notifications. Integration role: scalable lock alternative to simple spinning, useful when fairness matters more than minimal overhead. Risks/study notes: correctness depends on publishing lock-node fields before enqueue, release/acquire edges on `m_next` and `m_going`, and destruction is unchecked beyond ordinary usage discipline.

## `sources/mold/third-party/tbb/include/oneapi/tbb/queuing_rw_mutex.h`
Declares a fair queued reader-writer mutex interface, but defers core implementation to exported `r1` functions. Important symbols are `queuing_rw_mutex`, nested `scoped_lock`, lock state fields (`my_prev`, `my_next`, `my_state`, `my_going`, `my_internal_lock`), and exported operations `acquire`, `try_acquire`, `release`, `upgrade_to_writer`, `downgrade_to_reader`, `is_writer`. Depends on `_config.h`, mutex common helpers, profiling, and runtime implementation linkage. Integration role: stable public ABI for queued RW locking while keeping heavy logic out-of-line. Risks/study notes: header alone does not reveal state encoding; ABI coupling to runtime is critical.

## `sources/mold/third-party/tbb/include/oneapi/tbb/rw_mutex.h`
Implements a non-fair reader-writer mutex using `waitable_atomic` and address-based waiting. Important symbols are `rw_mutex`, `scoped_lock` alias, lock bits (`WRITER`, `WRITER_PENDING`, `READERS`, `ONE_READER`, `BUSY`), and upgrade/downgrade paths. Depends on scoped-lock helpers, waitable-atomic helpers, profiling, and runtime notify-by-address functions. Integration role: modern blocking RW mutex with writer-pending suppression of new readers. Risks/study notes: bitfield protocol is subtle, especially upgrade semantics and pending-writer wakeups; fairness is explicitly false.

## `sources/mold/third-party/tbb/include/oneapi/tbb/scalable_allocator.h`
Declares C ABI allocation entry points (`scalable_malloc`, `scalable_free`, aligned/posix/command APIs), memory-pool APIs in `rml`, and C++ wrapper allocator `scalable_allocator<T>`. Also optionally exposes a PMR resource via `scalable_memory_resource()`. Depends on `_config.h`, `_utils.h`, export macros, and `<memory_resource>` when available. Integration role: public allocator surface for tbbmalloc, with both C and C++ entry points. Risks/study notes: allocator behavior is runtime-linked, not visible here; exception throwing is compiled out when exceptions are disabled; pool API versioning is explicit in `MemPoolPolicy`.

## `sources/mold/third-party/tbb/include/oneapi/tbb/spin_mutex.h`
Implements a minimal unfair spin mutex over `std::atomic<bool>`. Important symbols are `spin_mutex`, `scoped_lock` alias, and `speculative_spin_mutex` typedef that switches to RTM-backed mutex if TSX intrinsics are available. Depends on mutex/scoped-lock helpers, `atomic_backoff`, profiling, and `_rtm_mutex.h`. Integration role: lowest-overhead mutex for very short critical sections. Risks/study notes: no fairness or sleeping path; misuse on long critical sections will waste CPU and hurt scaling.

## `sources/mold/third-party/tbb/include/oneapi/tbb/spin_rw_mutex.h`
Implements an unfair spinning RW mutex with writer preference. Important symbols mirror `rw_mutex`: lock bits, `lock/try_lock`, `lock_shared/try_lock_shared`, `upgrade`, `downgrade`, and `speculative_spin_rw_mutex` alias via TSX support. Depends on mutex helpers, `atomic_backoff`, profiling, and `_rtm_rw_mutex.h`. Integration role: fast RW primitive when critical sections are short and busy-waiting is acceptable. Risks/study notes: writer preference can starve readers under contention; upgrade path is lock-free but delicate.

## `sources/mold/third-party/tbb/include/oneapi/tbb/task.h`
Thin public namespace adapter for task-related APIs. It re-exports `suspend_point`, `resume`, `suspend` when resumable tasks are enabled, plus `current_context`. Depends entirely on `detail/_task.h` and `_config.h`. Integration role: compatibility/public façade rather than implementation. Risks/study notes: behavior surface here is compile-time gated by `__TBB_RESUMABLE_TASKS`.

## `sources/mold/third-party/tbb/include/oneapi/tbb/task_arena.h`
Defines `task_arena` and related helpers for isolating and constraining execution arenas. Key pieces are `task_arena_base`, `task_arena_function`, `enqueue_task`, `task_arena`, free helpers like `isolate`, `current_thread_index`, `max_concurrency`, and exported runtime hooks in `r1`. Depends on task internals, attach/init helpers, small-object allocation, task handles, and optionally NUMA/core binding via `info.h`. Integration role: user-facing control plane for arena creation, attaching, enqueueing, scoped execution, and optional parallel phases. Risks/study notes: much behavior is out-of-line in runtime; initialization/termination state machine and backward-compatibility layout constraints matter; `terminate()` is not thread-safe against concurrent use.

## `sources/mold/third-party/tbb/include/oneapi/tbb/task_group.h`
Implements task grouping, waiting, cancellation propagation, and context management. Important symbols are `task_group_context`, `task_group_base`, `task_group`, optional `isolated_task_group`, task wrappers (`function_task`, `function_stack_task`), and statuses `complete/canceled/not_complete`. Depends on task internals, wait-tree/context machinery, small-object allocation, profiling, exception helpers, and runtime `r1` context APIs. Integration role: central user API for ad hoc task spawning with cancellation-aware waits; also provides contexts used by algorithms. Risks/study notes: `task_group_context` has strict size/layout constraints for ABI; missing `wait()` triggers destructor cleanup and may throw `missing_wait`; proxy-context path is subtle.

## `sources/mold/third-party/tbb/include/oneapi/tbb/task_scheduler_observer.h`
Defines `task_scheduler_observer`, an opt-in callback interface for arena/scheduler entry and exit. Important symbols are `observe(bool)`, `on_scheduler_entry`, `on_scheduler_exit`, and internal proxy/busy counters. Depends on `task_arena.h` and runtime observer support. Integration role: instrumentation/extensibility hook for scheduler lifecycle. Risks/study notes: observation toggling is not thread-safe for concurrent callers; destructor disables observation to avoid callbacks into partially destroyed subclasses.

## `sources/mold/third-party/tbb/include/oneapi/tbb/tbb_allocator.h`
Provides `tbb_allocator<T>`, a thin allocator wrapper over runtime functions `allocate_memory`/`deallocate_memory`, plus `allocator_type()` reporting whether scalable allocation is active. Depends on `_utils.h`, export/runtime hooks, and optional allocator-traits compatibility shims. Integration role: legacy/general allocator façade that can route through TBB malloc integration or standard allocation depending on runtime state. Risks/study notes: `allocator_type()` naming is counterintuitive because it returns `standard` when `is_tbbmalloc_used()` is true.

## `sources/mold/third-party/tbb/include/oneapi/tbb/tbbmalloc_proxy.h`
Build/link integration header for replacing CRT allocation routines with TBB malloc, especially on Windows. Important symbols are MSVC `#pragma comment` link directives, the non-MSVC constructor shim invoking `__TBB_malloc_proxy()`, and `TBB_malloc_replacement_log`. Integration role: opt-in binary-level allocator interposition. Risks/study notes: largely platform/linker-specific; inclusion timing matters because comments state the binary must load during startup.

## `sources/mold/third-party/tbb/include/oneapi/tbb/tick_count.h`
Small timing utility wrapping a steady/high-resolution clock choice. Important symbols are `tick_count`, nested `interval_t`, `now()`, `resolution()`, and interval arithmetic operators. Depends only on `<chrono>` and namespace injection. Integration role: lightweight compatibility timing API. Risks/study notes: semantics are straightforward; clock selection prefers `high_resolution_clock` only when steady.

## `sources/mold/third-party/tbb/include/oneapi/tbb/version.h`
Declares compile-time version macros and runtime version-query functions. Important symbols/configuration are `TBB_VERSION_MAJOR/MINOR/PATCH`, `TBB_INTERFACE_VERSION`, `__TBB_BINARY_VERSION`, string-building macros, and exported `TBB_runtime_version()`/`TBB_runtime_interface_version()`. Integration role: ABI/version reporting for consumers, build scripts, and diagnostics. Risks/study notes: compile-time and runtime versions can differ; macro output also reflects debug/assert build flags.

## `sources/mold/third-party/tbb/include/tbb/blocked_nd_range.h`
Compatibility shim that only includes `../oneapi/tbb/blocked_nd_range.h`. No local symbols or logic; integration role is preserving legacy `tbb/...` include paths. Risk/study note: any behavior or ABI comes entirely from the `oneapi/tbb` header.

## `sources/mold/third-party/tbb/include/tbb/blocked_range.h`
Legacy include-path shim forwarding to `../oneapi/tbb/blocked_range.h`. Purpose is source compatibility for older includes. No local risks beyond accidental reliance on deprecated include layout.

## `sources/mold/third-party/tbb/include/tbb/blocked_range2d.h`
Pure forwarding header to `../oneapi/tbb/blocked_range2d.h`. Integration role is namespace/header migration support. Study note: inspect the oneAPI target for real implementation.

## `sources/mold/third-party/tbb/include/tbb/blocked_range3d.h`
Pure forwarding header to `../oneapi/tbb/blocked_range3d.h`. No local configuration or symbols. Only compatibility surface exists here.

## `sources/mold/third-party/tbb/include/tbb/blocked_rangeNd.h`
Pure forwarding header to `../oneapi/tbb/blocked_rangeNd.h`. Retains older mixed-case header name. No local implementation details.

## `sources/mold/third-party/tbb/include/tbb/cache_aligned_allocator.h`
Compatibility include wrapper for `../oneapi/tbb/cache_aligned_allocator.h`. Purpose is legacy include stability only. Real allocator semantics live in the forwarded header.

## `sources/mold/third-party/tbb/include/tbb/collaborative_call_once.h`
Forwarding shim to `../oneapi/tbb/collaborative_call_once.h`. No local logic or symbols. Integration role is compatibility with pre-oneAPI include paths.

## `sources/mold/third-party/tbb/include/tbb/combinable.h`
Compatibility wrapper that includes `../oneapi/tbb/combinable.h`. No local implementation. Study note: use the oneAPI header for actual code research.

## `sources/mold/third-party/tbb/include/tbb/concurrent_hash_map.h`
Forwarding header to `../oneapi/tbb/concurrent_hash_map.h`. Purpose is source compatibility. No local ABI-relevant code.

## `sources/mold/third-party/tbb/include/tbb/concurrent_lru_cache.h`
Simple include shim to `../oneapi/tbb/concurrent_lru_cache.h`. No local symbols. Behavior is wholly delegated.

## `sources/mold/third-party/tbb/include/tbb/concurrent_map.h`
Legacy include-path adapter for `../oneapi/tbb/concurrent_map.h`. No implementation here. Risk/study note: only header migration surface.

## `sources/mold/third-party/tbb/include/tbb/concurrent_priority_queue.h`
Compatibility shim forwarding to `../oneapi/tbb/concurrent_priority_queue.h`. No local code paths. Consumers get the oneAPI definition.

## `sources/mold/third-party/tbb/include/tbb/concurrent_queue.h`
Forwards to `../oneapi/tbb/concurrent_queue.h`. Exists to preserve older `#include <tbb/...>` usage. No local study target beyond that.

## `sources/mold/third-party/tbb/include/tbb/concurrent_set.h`
Forwarding compatibility header to `../oneapi/tbb/concurrent_set.h`. No local implementation or configuration. ABI is defined downstream.

## `sources/mold/third-party/tbb/include/tbb/concurrent_unordered_map.h`
Legacy include shim for `../oneapi/tbb/concurrent_unordered_map.h`. No local behavior. Study note: inspect the oneAPI header if needed.

## `sources/mold/third-party/tbb/include/tbb/concurrent_unordered_set.h`
Forwarding header to `../oneapi/tbb/concurrent_unordered_set.h`. Purpose is API/include compatibility only. No local risks.

## `sources/mold/third-party/tbb/include/tbb/concurrent_vector.h`
Includes `../oneapi/tbb/concurrent_vector.h` and nothing else. Integration role is backward-compatible include layout. No standalone logic.

## `sources/mold/third-party/tbb/include/tbb/enumerable_thread_specific.h`
Compatibility wrapper for `../oneapi/tbb/enumerable_thread_specific.h`. No local declarations. Behavior is delegated entirely.

## `sources/mold/third-party/tbb/include/tbb/flow_graph.h`
Thin forwarding header to `../oneapi/tbb/flow_graph.h`. Only purpose is preserving legacy include paths. No local study value beyond migration mapping.

## `sources/mold/third-party/tbb/include/tbb/flow_graph_abstractions.h`
Compatibility shim including `../oneapi/tbb/flow_graph_abstractions.h`. No local code. Real abstractions live in oneAPI path.

## `sources/mold/third-party/tbb/include/tbb/global_control.h`
Forwarding header to `../oneapi/tbb/global_control.h`. Keeps old include spelling working. No local implementation.

## `sources/mold/third-party/tbb/include/tbb/info.h`
Simple include bridge to `../oneapi/tbb/info.h`. No local symbols or config. All semantics are downstream.

## `sources/mold/third-party/tbb/include/tbb/memory_pool.h`
Compatibility include for `../oneapi/tbb/memory_pool.h`. No local implementation. Role is migration support.

## `sources/mold/third-party/tbb/include/tbb/mutex.h`
Forwarding shim to `../oneapi/tbb/mutex.h`. It contains no local logic. Study note: use oneAPI header for actual mutex behavior.

## `sources/mold/third-party/tbb/include/tbb/null_mutex.h`
Legacy wrapper including `../oneapi/tbb/null_mutex.h`. No local symbols. Only preserves include compatibility.

## `sources/mold/third-party/tbb/include/tbb/null_rw_mutex.h`
Simple forwarding header to `../oneapi/tbb/null_rw_mutex.h`. No local implementation. Delegated behavior only.

## `sources/mold/third-party/tbb/include/tbb/parallel_for.h`
Compatibility shim to `../oneapi/tbb/parallel_for.h`. No local code. Important only as old public include path.

## `sources/mold/third-party/tbb/include/tbb/parallel_for_each.h`
Forwards to `../oneapi/tbb/parallel_for_each.h`. No local implementation. Migration-support header only.

## `sources/mold/third-party/tbb/include/tbb/parallel_invoke.h`
Legacy include wrapper for `../oneapi/tbb/parallel_invoke.h`. No local symbols or config. Behavior is entirely in the oneAPI header.

## `sources/mold/third-party/tbb/include/tbb/parallel_pipeline.h`
Compatibility header including `../oneapi/tbb/parallel_pipeline.h`. No local logic. Useful only for preserving old includes.

## `sources/mold/third-party/tbb/include/tbb/parallel_reduce.h`
Forwarding shim to `../oneapi/tbb/parallel_reduce.h`. No local implementation. Study note: all reduction logic is in the oneAPI counterpart above.

## `sources/mold/third-party/tbb/include/tbb/parallel_scan.h`
Compatibility include wrapper for `../oneapi/tbb/parallel_scan.h`. No local code. Behavior and risks are inherited from the forwarded header.

## `sources/mold/third-party/tbb/include/tbb/parallel_sort.h`
Pure forwarding header to `../oneapi/tbb/parallel_sort.h`. No local implementation. Exists for source compatibility.

## `sources/mold/third-party/tbb/include/tbb/partitioner.h`
Legacy include-path shim to `../oneapi/tbb/partitioner.h`. No local definitions. All partitioner behavior is delegated.

## `sources/mold/third-party/tbb/include/tbb/profiling.h`
Simple compatibility wrapper including `../oneapi/tbb/profiling.h`. No local instrumentation code. Use the oneAPI header for actual profiling surface.

## `sources/mold/third-party/tbb/include/tbb/queuing_mutex.h`
Forwarding header to `../oneapi/tbb/queuing_mutex.h`. No local logic. Compatibility role only.

## `sources/mold/third-party/tbb/include/tbb/queuing_rw_mutex.h`
Compatibility shim including `../oneapi/tbb/queuing_rw_mutex.h`. No local implementation. ABI and behavior live in the oneAPI header/runtime.

## `sources/mold/third-party/tbb/include/tbb/rw_mutex.h`
Legacy wrapper for `../oneapi/tbb/rw_mutex.h`. No local code. Real implementation is delegated.

## `sources/mold/third-party/tbb/include/tbb/scalable_allocator.h`
Forwards to `../oneapi/tbb/scalable_allocator.h`. No local allocator code. Include-path compatibility only.

## `sources/mold/third-party/tbb/include/tbb/spin_mutex.h`
Compatibility include wrapper for `../oneapi/tbb/spin_mutex.h`. No local implementation. All semantics are downstream.

## `sources/mold/third-party/tbb/include/tbb/spin_rw_mutex.h`
Forwarding shim to `../oneapi/tbb/spin_rw_mutex.h`. No local symbols. Migration-only header.

## `sources/mold/third-party/tbb/include/tbb/task.h`
Simple include shim to `../oneapi/tbb/task.h`. No local logic. Preserves legacy public include layout.

## `sources/mold/third-party/tbb/include/tbb/task_arena.h`
Compatibility header that only includes `../oneapi/tbb/task_arena.h`. No local implementation. Behavior fully delegated.

## `sources/mold/third-party/tbb/include/tbb/task_group.h`
Forwarding wrapper to `../oneapi/tbb/task_group.h`. No local symbols. Use oneAPI header for actual task-group behavior.

## `sources/mold/third-party/tbb/include/tbb/task_scheduler_observer.h`
Legacy include shim for `../oneapi/tbb/task_scheduler_observer.h`. No local code. Only preserves source compatibility.

## `sources/mold/third-party/tbb/include/tbb/tbb.h`
Umbrella compatibility header forwarding to `../oneapi/tbb.h`. Role is legacy top-level include path. No local implementation details.

## `sources/mold/third-party/tbb/include/tbb/tbb_allocator.h`
Forwarding shim to `../oneapi/tbb/tbb_allocator.h`. No local allocator logic. Downstream oneAPI header defines behavior.

## `sources/mold/third-party/tbb/include/tbb/tbbmalloc_proxy.h`
Compatibility wrapper for `../oneapi/tbb/tbbmalloc_proxy.h`. No local proxy logic. Binary-interposition details are in the forwarded header.

## `sources/mold/third-party/tbb/include/tbb/tick_count.h`
Simple forwarding header to `../oneapi/tbb/tick_count.h`. No local code. Legacy include-path support only.

## `sources/mold/third-party/tbb/include/tbb/version.h`
Compatibility include wrapper for `../oneapi/tbb/version.h`. No local version logic. Runtime/compile-time versioning is delegated.

## `sources/mold/third-party/tbb/integration/cmake/generate_vars.cmake`
CMake helper for generating environment setup scripts from templates. Important configuration inputs are `SOURCE_DIR`, `BINARY_DIR`, `BIN_PATH`, `TBB_INSTALL_VARS`, `TBB_CMAKE_INSTALL_LIBDIR`, `VARS_TEMPLATE`, and `VARS_NAME`; it uses `configure_file` and platform-specific path substitutions such as `TBBROOT_REPLACEMENT`, `LIBRARY_PATH_REPLACEMENT`, `BINARY_PATH_REPLACEMENT`, and `CMAKE_ENVIRONMENT_SOURCING_STRING`. Integration role: emits runtime/install-time vars scripts for oneTBB packaging. Risks/study notes: output is only generated if missing in the non-install case, so stale generated files can persist; the comment has a typo (“Reuired”), but logic is clear.
