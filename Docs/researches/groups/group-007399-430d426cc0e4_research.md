## `sources/mold/third-party/tbb/examples/task_group/sudoku/sudoku.cpp`
- Purpose: example Sudoku solver showing `oneapi::tbb::task_group` fan-out search with optional early cancellation and thread-count control via `global_control`.
- Important symbols: `board_element { solved_element, potential_set }`; global knobs `find_one`, `verbose`, `nSols`, `init_values`; helpers `calculate_potentials`, `examine_potentials`, `valid_board`, `partial_solve`, `solve`.
- Dependencies: TBB runtime (`task_group`, `tick_count`, `global_control`) plus example CLI helpers from `common/utility/*`.
- Integration role: standalone demo binary that either uses a built-in puzzle or loads 81 integers from a file, then benchmarks solving across a thread range.
- Risks: heavy reliance on globals makes the program non-reentrant; `partial_solve` recursively spawns tasks and copies whole boards, so branching overhead can dominate; lambda uses `const_cast` on a copied `std::vector`, which is safe here but stylistically brittle; `first_potential_set` advances linearly and is not a heuristic choice.
- Study notes: `potential_set` is a 9-bit mask, and singleton detection is implemented with explicit `case 1/2/4/.../256` instead of bit math; early pruning comes from repeated singleton propagation before parallel branching.

## `sources/mold/third-party/tbb/examples/test_all/fibonacci/CMakeLists.txt`
- Purpose: minimal CMake target for the TBB Fibonacci example used by the `test_all` example suite.
- Important configuration: `cmake_minimum_required(VERSION 3.5.0...3.31.3)`, `include(../../common/cmake/common.cmake)`, `set_common_project_settings(tbb)`, Linux-only `rt` link via generator expression, `TBB_CXX_STD_FLAG` compile option.
- Dependencies: imported target `TBB::tbb`, `Threads::Threads`, helper macro `add_execution_target`.
- Integration role: builds `fibonacci`, then registers a `run_fibonacci` execution target using the produced executable path.
- Risks: behavior depends on `common.cmake` definitions not shown here; `ARGS` is empty, so runtime coverage is just default example behavior unless outer harness overrides it.
- Study notes: this is a good reference for how bundled TBB examples are wired into CMake without extra install logic.

## `sources/mold/third-party/tbb/examples/test_all/fibonacci/fibonacci.cpp`
- Purpose: correctness/coverage example that computes Fibonacci numbers through several serial and parallel TBB mechanisms, then cross-checks all results.
- Important symbols: `value = long long`; matrix-based formulation via `Matrix2x2`; benchmark helper `Measure`; parallel variants `SharedSerialFib`, `ConcurrentHashSerialFib`, `ParallelPipeFib`, `parallel_reduceFib`, `parallel_scanFib`.
- Dependencies: wide TBB surface area including `concurrent_vector`, `concurrent_queue`, `concurrent_hash_map`, `parallel_for`, `parallel_reduce`, `parallel_scan`, `parallel_pipeline`, `spin_mutex`, `queuing_mutex`, `global_control`; standard threading/mutex headers.
- Integration role: exercises many core containers/algorithms in one executable, effectively acting as a smoke test for the TBB library build and runtime behavior.
- Risks: arithmetic intentionally wraps in `long long` for large `n`; several algorithms are deliberately inefficient or contention-heavy; shared-global versions (`SharedA/B/I/N`) are not general-purpose implementations, only synchronization demos; `parallel_scanFib` manually `new[]`/`delete[]`s.
- Study notes: useful for seeing canonical TBB body patterns (`blocked_range`, split constructors, `join`, `reverse_join`); the queue/pipeline examples show concurrent containers used as algorithm building blocks rather than classic producer-consumer queues.

## `sources/mold/third-party/tbb/include/oneapi/tbb.h`
- Purpose: umbrella header that bulk-includes almost all public oneTBB functionality except allocator libraries and some third-party-dependent headers.
- Important symbols/configuration: guarded by `__TBB_tbb_H`; conditional include of `tbb/concurrent_lru_cache.h` under `TBB_PREVIEW_CONCURRENT_LRU_CACHE`.
- Dependencies: pulls in ranges, allocators, concurrent containers, flow graph, tasking, parallel algorithms, mutexes, schedulers, timing, and version headers.
- Integration role: convenience include for consumers who want a single public entry point instead of fine-grained headers.
- Risks: compile-time cost and macro-surface expansion are much larger than targeted includes; preview features depend on build macros.
- Study notes: file is purely aggregation; no ABI logic beyond what the included headers expose.

## `sources/mold/third-party/tbb/include/oneapi/tbb/blocked_nd_range.h`
- Purpose: public N-dimensional range abstraction for partitioning algorithms, generalizing `blocked_range2d/3d`.
- Important symbols: `blocked_nd_range_impl<Value, N>` storing `std::array<blocked_range<Value>, N>`; `dim_count()`, `dim()`, `empty()`, `is_divisible()`, split constructors, C-array size constructor, optional CTAD guides.
- Dependencies: `blocked_range.h`, `_template_helpers.h`, `_range_common.h`, `_config.h`, `_namespace_injection.h`.
- Integration role: feeds TBB algorithms that consume Range-concept objects while allowing arbitrary dimensionality.
- Risks: split selection uses floating-point normalized-size comparison, so proportionality is approximate; constructor overloads have compiler-version workarounds and CTAD only under preview macros; `N == 0` is rejected by `static_assert`.
- Study notes: split chooses the “largest relative dimension” by comparing `size * other.grainsize`; this is the modern replacement for preview-era `blocked_rangeNd`.

## `sources/mold/third-party/tbb/include/oneapi/tbb/blocked_range.h`
- Purpose: core 1D Range-concept type used by `parallel_for`, `parallel_reduce`, `parallel_scan`, and other partitioned algorithms.
- Important symbols: template `blocked_range<Value>` with `begin()`, `end()`, `size()`, `grainsize()`, `empty()`, `is_divisible()`, split and proportional-split constructors; private `do_split` helpers.
- Dependencies: `_range_common.h` for `split`/`proportional_split` and range constraints, `version.h`.
- Integration role: foundational partitioning primitive reused directly and friended by higher-dimensional range types.
- Risks: requires `Value` to support subtraction/addition/order semantics expected by splitting logic; proportional split uses float math and documents inexactness for very large ranges.
- Study notes: declaration order of `my_end` before `my_begin` is intentionally required for the splitting constructor; assertions encode the key Range invariants.

## `sources/mold/third-party/tbb/include/oneapi/tbb/blocked_range2d.h`
- Purpose: 2D Range-concept wrapper over row and column `blocked_range`s.
- Important symbols: `blocked_range2d<RowValue, ColValue>`; `rows()`, `cols()`, `empty()`, `is_divisible()`, `do_split`.
- Dependencies: `blocked_range.h`, `_range_common.h`, `_config.h`, `_namespace_injection.h`.
- Integration role: supports tiled 2D iteration spaces for algorithms like matrix/image processing.
- Risks: split heuristic is simple aspect-ratio-by-grainsize comparison; there is no explicit CTAD or advanced constructor logic here.
- Study notes: the split mutates either `my_rows.my_begin` or `my_cols.my_begin` through friendship with `blocked_range`.

## `sources/mold/third-party/tbb/include/oneapi/tbb/blocked_range3d.h`
- Purpose: 3D counterpart to `blocked_range2d`, modeling page/row/column iteration spaces.
- Important symbols: `blocked_range3d<PageValue, RowValue, ColValue>`; accessors `pages()`, `rows()`, `cols()`; `do_split` chooses one dimension to divide.
- Dependencies: `blocked_range.h`, `_config.h`, `_namespace_injection.h`.
- Integration role: enables hierarchical partitioning of volumetric or tensor-like loops in TBB algorithms.
- Risks: split heuristic is pairwise and approximate, not globally optimal; older copyright/update range suggests this header is comparatively stable/legacy.
- Study notes: `do_split` compares normalized sizes across dimensions and updates the chosen dimension’s private `my_begin` directly.

## `sources/mold/third-party/tbb/include/oneapi/tbb/blocked_rangeNd.h`
- Purpose: preview-era N-dimensional range API retained behind `TBB_PREVIEW_BLOCKED_RANGE_ND`.
- Important symbols/configuration: hard `#error` unless preview macro is enabled; alias `blocked_rangeNd = blocked_rangeNd_impl<Value, N>`; `ndims()`, `dim()`, split constructors.
- Dependencies: same conceptual stack as `blocked_nd_range.h` but older naming and less polished public surface.
- Integration role: backward-compatibility or experimental path for code using the older `blocked_rangeNd` spelling.
- Risks: preview-only header means unstable API expectation; lacks the newer C-array constructor and richer deduction guides present in `blocked_nd_range.h`.
- Study notes: implementation is structurally almost the same as `blocked_nd_range_impl`, making it mainly a legacy compatibility layer.

## `sources/mold/third-party/tbb/include/oneapi/tbb/cache_aligned_allocator.h`
- Purpose: allocator and PMR resource wrappers that force cache-line-aligned allocations to reduce false sharing.
- Important symbols: exported low-level hooks `r1::cache_aligned_allocate/deallocate/cache_line_size`; template `cache_aligned_allocator<T>`; optional `cache_aligned_resource` for `std::pmr`.
- Dependencies: `_utils.h`, `_namespace_injection.h`, `<memory_resource>` when available; runtime allocation helpers in namespace `r1`.
- Integration role: default allocator for several TBB containers and a public utility for user data structures that benefit from cache alignment.
- Risks: PMR wrapper stores the original base pointer in a header immediately before the aligned result, so correctness depends on alignment/size bookkeeping; `max_size()` depends on runtime cache-line size; old allocator-traits compatibility code remains for broken standard libraries.
- Study notes: `correct_alignment` promotes requested alignment to at least cache-line size; equality is always true for allocator instances.

## `sources/mold/third-party/tbb/include/oneapi/tbb/collaborative_call_once.h`
- Purpose: specialized once-initialization primitive where non-winning threads help drain the winner’s task arena instead of passively blocking.
- Important symbols: `collaborative_once_runner`, `collaborative_once_flag`, `collaborative_call_stack_task<F>`, public `collaborative_call_once(flag, fn, args...)`.
- Dependencies: TBB internals around `task`, `task_arena`, `task_group_context`, `wait_context`, isolation helpers, plus atomics.
- Integration role: advanced synchronization utility for initialization work that can benefit from task collaboration under TBB scheduling.
- Risks: implementation is subtle and heavily stateful, with pointer-bit packing in `m_state`, lifetime extension via reference counts, and exception-sensitive state transitions; misuse after destroying the flag is guarded only by asserts in debug builds.
- Study notes: winner thread constructs arena/storage lazily, sets `m_is_ready` only after entering execution, and moonlighting threads call `assist()` to wait cooperatively inside the same arena.

## `sources/mold/third-party/tbb/include/oneapi/tbb/combinable.h`
- Purpose: lightweight public wrapper for per-thread storage with optional reduction across thread-local values.
- Important symbols: `combinable<T>` over `enumerable_thread_specific<T, cache_aligned_allocator<T>, ets_no_key>`; methods `local`, `clear`, `combine`, `combine_each`.
- Dependencies: `enumerable_thread_specific.h`, `cache_aligned_allocator.h`.
- Integration role: user-facing convenience API for thread-local accumulation patterns in parallel algorithms.
- Risks: behavior is almost entirely delegated to ETS internals; copying/moving semantics are not surfaced here, so users need to understand ETS behavior from the underlying type.
- Study notes: the class is intentionally tiny; the notable design choice is default cache-aligned allocation for per-thread slots.

## `sources/mold/third-party/tbb/include/oneapi/tbb/concurrent_hash_map.h`
- Purpose: lock-based concurrent hash map with segmented bucket growth, fine-grained accessors, range support, and optional preview mutex customization.
- Important symbols: internal `hash_map_base`, `bucket`, `node`, `bucket_accessor`; public `concurrent_hash_map<Key,T,...>`, `accessor`, `const_accessor`, `range_type`; state markers `rehash_req_flag` and `empty_rehashed_flag`.
- Dependencies: many TBB internals (`spin_rw_mutex`, allocators, hash helpers, range helpers, assertion/utils) plus atomics and STL utilities.
- Integration role: major concurrent associative container in the TBB API; also exercised by the Fibonacci example in this subset.
- Risks: implementation is complex and sensitive to memory ordering, bucket rehash state, and accessor lifetime; `rehash()`/iteration/serial APIs are explicitly not generally concurrent-safe; internal growth and lazy rehashing make debugging harder.
- Study notes: inserts/finds go through a single `lookup` template that handles growth, retries on mask races, and optional accessor locking; accessors pin node mutexes, which is central to safe element-level access.

## `sources/mold/third-party/tbb/include/oneapi/tbb/concurrent_lru_cache.h`
- Purpose: preview concurrent LRU cache built around serialized aggregator operations plus lazy value construction.
- Important symbols/configuration: gated by `TBB_PREVIEW_CONCURRENT_LRU_CACHE`; `concurrent_lru_cache<KeyT, ValT, KeyToValFunctorT>`; `handle_object`; storage in `std::map` plus LRU `std::list`; operations `retrieve_aggregator_operation` and `signal_end_of_usage_aggregator_operation`.
- Dependencies: `_aggregator.h`, `_assert.h`, STL `map/list/algorithm`, atomics.
- Integration role: experimental high-level cache container layered on TBB’s aggregator pattern rather than fine-grained locking.
- Risks: whole-cache mutation is serialized through the aggregator, so scalability depends on operation batching; cached value creation occurs outside the aggregator and relies on `my_is_ready` handoff; cache entries are reference-counted manually.
- Study notes: `operator[]` either creates a placeholder and computes the value or waits until another thread finishes; eviction happens only when the last handle is released.

## `sources/mold/third-party/tbb/include/oneapi/tbb/concurrent_map.h`
- Purpose: ordered concurrent map/multimap adapters built on the internal concurrent skip list.
- Important symbols: `map_traits`, `concurrent_map`, `concurrent_multimap`; map conveniences `at`, `operator[]`, forwarding `insert`, and `merge` overloads.
- Dependencies: `detail/_concurrent_skip_list.h`, `tbb_allocator.h`, `<functional>`, tuples/utilities.
- Integration role: provides ordered associative containers with a standard-map-like facade over TBB skip-list internals.
- Risks: `operator[]`/`at` semantics look STL-like but rely on skip-list concurrency semantics not visible here; merge correctness/performance depends on base implementation.
- Study notes: most logic is facade-only; the interesting visible part is trait adaptation from key/value pairs to the generic skip-list base.

## `sources/mold/third-party/tbb/include/oneapi/tbb/concurrent_priority_queue.h`
- Purpose: thread-safe priority queue using an aggregator to batch pushes/pops and a vector-backed heap with a deferred-heapify region.
- Important symbols: `concurrent_priority_queue<T, Compare, Allocator>`; internal `cpq_operation`, `handle_operations`, `heapify`, `reheap`; `mark` splits heapified vs newly appended elements.
- Dependencies: `_aggregator.h`, allocator/range/container helpers, `cache_aligned_allocator`, STL `vector`, functional/type-traits.
- Integration role: public concurrent container for priority-ordered work queues.
- Risks: `size()`/`empty()` are explicitly raciness-prone observational methods; many operations can throw `bad_alloc`; correctness depends on aggregator serialization and the `mark` invariant.
- Study notes: first pass handles cheap pushes and opportunistic pops from the unheapified tail, second pass does full heap pops, then leftover appended elements are heapified in batch.

## `sources/mold/third-party/tbb/include/oneapi/tbb/concurrent_queue.h`
- Purpose: public unbounded and bounded concurrent FIFO queues implemented over a shared queue representation with ticket-based head/tail counters.
- Important symbols: `internal_try_pop_impl`; `concurrent_queue<T, Allocator>`; `concurrent_bounded_queue<T, Allocator>`; monitor tags `cbq_slots_avail_tag` / `cbq_items_avail_tag`; runtime hooks in `r1` for bounded-queue waiting.
- Dependencies: `_concurrent_queue_base.h`, allocator helpers, `cache_aligned_allocator`, exported monitor allocation/wait/notify functions.
- Integration role: core TBB concurrent container used directly by examples and by higher-level patterns requiring MPMC queues.
- Risks: iterator and size/empty APIs are marked unsafe/debug-only or observationally racy; bounded queue blocking semantics depend on abort state and runtime monitor support; allocator mismatch on move/swap triggers slower element-wise paths.
- Study notes: unbounded queue uses non-blocking ticket reservation; bounded queue adds monitor-based waiting around the same representation and exposes `abort()` to break blocked waiters.

## `sources/mold/third-party/tbb/include/oneapi/tbb/concurrent_set.h`
- Purpose: ordered concurrent set/multiset wrappers over the same skip-list base used by `concurrent_map`.
- Important symbols: `set_traits`, `concurrent_set`, `concurrent_multiset`, and merge overloads between set/multiset variants.
- Dependencies: `detail/_concurrent_skip_list.h`, `tbb_allocator.h`, standard functional/utility headers.
- Integration role: provides ordered key-only concurrent associative containers in the public API.
- Risks: nearly all concurrency and node-management behavior lives in the hidden base; visible API surface is thin and standard-library-like, so users may over-assume STL equivalence.
- Study notes: unlike map wrappers, there is no `operator[]`; the main visible specialization work is trait binding where key and value are the same type.

## `sources/mold/third-party/tbb/include/oneapi/tbb/concurrent_unordered_map.h`
- Purpose: unordered concurrent map/multimap wrappers over `concurrent_unordered_base`.
- Important symbols: `concurrent_unordered_map_traits`, `concurrent_unordered_map`, `concurrent_unordered_multimap`; conveniences `operator[]`, `at`, forwarding `insert`, and cross-variant `merge`.
- Dependencies: `detail/_concurrent_unordered_base.h`, `tbb_allocator.h`, `<functional>`.
- Integration role: hash-based public concurrent associative container with a standard unordered-map-like facade.
- Risks: `at` throws different exception ids for const vs non-const overloads (`invalid_key` vs `out_of_range`) as written here; actual concurrency guarantees and bucket behavior depend on the hidden base.
- Study notes: deduction guides are extensive because constructor overload sets are ambiguous with bucket-count/hash/equality/allocator parameters; the visible layer mainly adapts standard container ergonomics onto the generic base.
