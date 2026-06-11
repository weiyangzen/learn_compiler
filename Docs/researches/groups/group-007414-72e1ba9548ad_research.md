## `sources/mold/third-party/tbb/test/conformance/conformance_blocked_rangeNd.cpp`
- Purpose: conformance coverage for preview `oneapi::tbb::blocked_rangeNd`, validating construction, emptiness/divisibility semantics, splitting behavior, proportional splitting, and `parallel_for` integration across `N=4` dimensions.
- Important symbols/config: `#define TBB_PREVIEW_BLOCKED_RANGE_ND 1` gates the API; `AbstractValueType` is a deliberately minimal value-concept probe; `range_utils<range_t, N>` recursively builds/checks N-D arrays, synthesizes ranges via `make_range`, and validates split boundaries.
- Dependencies: uses TBB `blocked_rangeNd`, `blocked_range`, `parallel_for`, `global_control`; test infrastructure from `common/test.h`, `utils_assert`, `utils_concurrency_limit`, and `oneapi::tbb::detail::make_index_sequence`.
- Integration role: this is effectively an API contract test for both generic value types and plain `int`, including scheduler interaction under varying `max_allowed_parallelism` and preview-only proportional splitting.
- Risks/study notes: dimensional recursion and `1 << (20 / DimAmount - 1)` sizing are easy to misread; split validation assumes exactly one dimension is partitioned; GCC warning suppression around braced initializer expansion signals portability sensitivity in template pack construction.

## `sources/mold/third-party/tbb/test/conformance/conformance_broadcast_node.cpp`
- Purpose: validates `flow::broadcast_node` forwarding, buffering, inheritance, and copy-constructor semantics.
- Important symbols/config: `input_msg` is a constrained message type from `conformance::message`; tests call reusable helpers `test_forwarding`, `test_buffering`, and `test_inheritance`.
- Dependencies: entirely driven by `conformance_flowgraph.h` plus TBB flow graph classes such as `graph`, `broadcast_node`, and custom `test_push_receiver`.
- Integration role: checks that copied nodes stay attached to the same `graph` but do not clone predecessor/successor edges, which matters for graph composition and node duplication semantics.
- Risks/study notes: copy-constructor test is the most behaviorally important part; it distinguishes copied node state from copied graph topology, a common source of subtle flow-graph misunderstandings.

## `sources/mold/third-party/tbb/test/conformance/conformance_buffer_node.cpp`
- Purpose: conformance tests for `flow::buffer_node`, especially single-push forwarding, buffering, copy construction, inheritance, and observable `try_put`/`try_get` behavior.
- Important symbols/config: `#define CONFORMANCE_BUFFERING_NODES` likely enables buffering-node-specific helpers in `conformance_flowgraph.h`; `"buffer_node methods"` explicitly checks empty `try_get` and arbitrary retrieval order.
- Dependencies: TBB flow graph `buffer_node`, `graph`; shared helper suite in `conformance_flowgraph.h`.
- Integration role: exercises the node as a buffering primitive in flow graphs, including copy-ctor semantics for “same graph, empty state, no copied links”.
- Risks/study notes: ordering is intentionally unspecified and tested as arbitrary; this file is a good reference for what the conformance suite considers stable API versus implementation freedom.

## `sources/mold/third-party/tbb/test/conformance/conformance_collaborative_call_once.cpp`
- Purpose: verifies `collaborative_once_flag` traits and `collaborative_call_once` single-execution behavior under serial, concurrent, and exception-producing scenarios.
- Important symbols/config: trait checks require default constructible but non-copyable/non-movable flag type; concurrent execution uses `utils::SpinBarrier`, `NativeParallelFor`, and `task_group`; exception test is gated by `#if TBB_USE_EXCEPTIONS`.
- Dependencies: `oneapi/tbb/collaborative_call_once.h`, `parallel_for`, `task_group`, plus common test/concurrency utilities.
- Integration role: defines the expected once-only semantics in multi-threaded contexts, including the rule that only the winning caller receives the exception.
- Risks/study notes: the exception test is the sharpest contract point; it distinguishes collaborative participation from exception propagation, which has correctness implications for callers assuming all waiters may see failure.

## `sources/mold/third-party/tbb/test/conformance/conformance_combinable.cpp`
- Purpose: broad conformance coverage for `oneapi::tbb::combinable`, spanning scalar/vector accumulation, copy/move operations, initialization functors, `combine`/`combine_each`, `clear`, and thread-local slot allocation behavior.
- Important symbols/config: `minimalCombinable` tracks construction/destruction; `ParallelScalarBody` and `ParallelVectorForBody` drive `parallel_for`; `RunParallelScalarTests`, `RunParallelVectorTests`, and `RunMoveSemanticsForStateTrackableObjectTest` are the core harnesses; thread counts are limited to `1..4`.
- Dependencies: `combinable`, `parallel_for`, `blocked_range`, `global_control`, `tbb_allocator`, plus numerous common helpers such as `StateTrackable`, `SpinBarrier`, and move-support fixtures.
- Integration role: this file validates `combinable` as a thread-local accumulation primitive usable with PODs, user-defined types, and allocator-backed containers, and checks that copy/move semantics preserve or transfer local state as intended.
- Risks/study notes: it mixes API contract checks with lifecycle accounting; the local-allocation test is subtle because `local(bool&)` must report first access correctly per slot; equality on floating-point sums is accepted here because the workload intentionally avoids accumulated rounding drift.

## `sources/mold/third-party/tbb/test/conformance/conformance_composite_node.cpp`
- Purpose: tests `flow::composite_node` inheritance, external port wiring, visible/internal node registration, and message propagation through a composed subgraph.
- Important symbols/config: `adder` is a concrete composite node wrapping `join_node`, `function_node`, and `queue_node`; `compare<N,...>` recursively checks that `input_ports()`/`output_ports()` return references to the originally bound ports.
- Dependencies: `conformance_flowgraph.h` and many TBB flow graph node types, including `split_node`, `input_node`, `multifunction_node`, `indexer_node`, `sequencer_node`, etc.
- Integration role: verifies composite-node plumbing for both trivial and high-arity tuples, and demonstrates how external ports expose an internal graph fragment as a reusable node.
- Risks/study notes: this is more about type/port wiring than scheduling; the large tuple tests are valuable for catching template-pack/port-index regressions and API breakage in graph composition support.

## `sources/mold/third-party/tbb/test/conformance/conformance_concurrent_hash_map.cpp`
- Purpose: major conformance suite for `concurrent_hash_map`, covering type aliases, insertion/find/erase, iterators/ranges, rehash, copy/assignment/move, exception safety, allocator traits, CTAD, comparisons, and heterogeneous lookup/insert/erase.
- Important symbols/config: custom `MyKey`, `MyData`, `MyHashCompare`, `YourHashCompare`, counting allocators, and `MyDataCount`/`MyDataCountLimit` let the test observe interface use, allocation behavior, and failure cleanup precisely; helpers such as `FillTable`, `CheckTable`, `TestInsertFindErase`, and `TestConcurrency` drive most scenarios.
- Dependencies: `oneapi/tbb/concurrent_hash_map.h`, `parallel_for`, `global_control`, and an extensive common test layer for move support, initializer lists, comparisons, allocators, and state tracking.
- Integration role: serves as the central semantic test for TBB’s lock-partitioned hash table, including accessor-based synchronization, bucket/range traversal, and transparent heterogeneous operations.
- Risks/study notes: several tests are specifically hunting concurrency bugs: same-key races, deadlock-prone same-chain insertion (`InnerInsert`), misuse of accessor constness (`FakeExclusive`), and strong-guarantee behavior during allocator/element-construction failures. The heterogeneous-key block is especially useful for understanding transparent lookup guarantees without temporary key construction.

## `sources/mold/third-party/tbb/test/conformance/conformance_concurrent_lru_cache.cpp`
- Purpose: preview-API sanity checks for `concurrent_lru_cache`, focused on construction, handle move behavior, boolean conversion, cache hits, and LRU history sizing.
- Important symbols/config: `#define TBB_PREVIEW_CONCURRENT_LRU_CACHE 1` enables the API; tests use preset fixtures from `common/concurrent_lru_cache_common.h` such as `preset_default`, `preset1`, `preset_call_count`, and `preset_instance_count`.
- Dependencies: `oneapi/tbb/concurrent_lru_cache.h` plus preset/test support from the common helper header.
- Integration role: validates the public handle-based access pattern (`cache[key]` returning a handle) and the basic caching contract that repeated hits do not re-run the value callback.
- Risks/study notes: coverage here is intentionally shallow compared with other container files; it is mainly API smoke coverage for a preview feature, so deeper eviction/concurrency guarantees are not visible in this file.

## `sources/mold/third-party/tbb/test/conformance/conformance_concurrent_map.cpp`
- Purpose: conformance tests for ordered associative containers `concurrent_map` and `concurrent_multimap`.
- Important symbols/config: `AllowMultimapping` specialization informs shared helpers that duplicates are legal for `concurrent_multimap`; `map_type`/`multimap_type` use `LocalCountingAllocator`; `COMapTraits` and `COMultimapTraits` feed generic move/allocator test helpers.
- Dependencies: `oneapi/tbb/concurrent_map.h` and shared ordered-container test logic in `common/concurrent_ordered_common.h`.
- Integration role: this file mostly binds generic test infrastructure to the concrete ordered map types: member types, basic operations, concurrency, move support, initializer lists, node handling, allocator traits, heterogeneous overloads, CTAD, comparisons, and merge.
- Risks/study notes: the interesting behavior largely lives in the shared helper layer, so this file is best read as a matrix of required features rather than as standalone algorithmic logic. There is a duplicated test-case title string for `concurrent_multimap` move semantics.

## `sources/mold/third-party/tbb/test/conformance/conformance_concurrent_priority_queue.cpp`
- Purpose: comprehensive tests for `concurrent_priority_queue` covering constructors, assignment, clear/swap, serial and parallel push/pop, move semantics, allocator-aware move behavior, `emplace`, CTAD, allocator traits, and comparisons.
- Important symbols/config: `MoveOperationTrackerBase` counts copy/move special member usage; `CPQSrcFixture` seeds queues for move tests; `LessA` asserts against unintended comparator default construction; `test_move_support_in_push_pop` and `test_concurrent` are key behavioral tests.
- Dependencies: `common/concurrent_priority_queue_common.h` provides generic push/pop stress tests; other common headers supply initializer-list, move-support, allocator-traits, and comparison helpers.
- Integration role: validates the priority queue both as a concurrent data structure and as an STL-like container with allocator/comparator correctness and modern C++ construction semantics.
- Risks/study notes: the move tests distinguish “steal” moves from per-element moves based on allocator compatibility; this is important for ABI/performance expectations. Ordering checks rely on repeated `try_pop` producing descending priority under `std::less`.

## `sources/mold/third-party/tbb/test/conformance/conformance_concurrent_queue.cpp`
- Purpose: very broad conformance suite for `concurrent_queue` and `concurrent_bounded_queue`, including constructors, emptiness/fullness, capacity, clear, iterators, copy/move, push/pop concurrency, exception safety, abort semantics, `emplace`, CTAD, allocator interactions, and support for minimal object types.
- Important symbols/config: custom wrappers (`ConcQWithCapacity`, `ConcQWithSizeWrapper`, `ConcQPushPopWrapper`) expose size/capacity helpers for testing; `Body<CQ,T>` and `TestPushPop` drive heavy concurrent push/pop validation; several custom value types (`Bar`, `BarEx`, `FooEx`, `MinimalisticObject`) probe lifecycle and exception edges.
- Dependencies: `oneapi/tbb/concurrent_queue.h`, `cache_aligned_allocator`, many common allocator/move/comparison helpers, and native parallel utilities.
- Integration role: this is the main executable specification for both unbounded and bounded queue variants, especially around blocking/nonblocking behavior, signed size semantics for bounded queues, and move/allocator behavior after container transfer.
- Risks/study notes: several tests target historically tricky semantics: negative size while consumers block, `abort()` waking blocked producers/consumers, move assignment with equal vs unequal allocators, iterator behavior via `unsafe_begin/end`, and exception consistency during push/pop. This file is dense and worth studying in functional clusters rather than top-to-bottom.

## `sources/mold/third-party/tbb/test/conformance/conformance_concurrent_set.cpp`
- Purpose: conformance tests for ordered `concurrent_set` and `concurrent_multiset`.
- Important symbols/config: `AllowMultimapping` specialization marks `concurrent_multiset` as duplicate-accepting; `set_type`/`multiset_type` use local counting allocators; `COSetTraits`/`COMultisetTraits` connect to generic move-support tests.
- Dependencies: `oneapi/tbb/concurrent_set.h` and shared ordered-container helper layer from `common/concurrent_ordered_common.h`.
- Integration role: mostly a feature matrix binding generic tests to the set types: member aliases, concurrency, move semantics, initializer lists, node handling, allocator traits, heterogeneous overloads, CTAD, comparisons, and merge.
- Risks/study notes: as with the ordered map file, most substantive behavior is delegated to helper templates. There are duplicated/misaligned test titles (`concurrent_multimap` wording appears in a multiset file), which is harmless for logic but noisy for test reporting.

## `sources/mold/third-party/tbb/test/conformance/conformance_concurrent_unordered_map.cpp`
- Purpose: conformance tests for `concurrent_unordered_map` and `concurrent_unordered_multimap`, including member types, basic/concurrent operations, move semantics, initializer lists, node handling, allocator traits, heterogeneous overloads, CTAD, comparisons, and merge.
- Important symbols/config: `AllowMultimapping` marks multimap behavior; `test_member_types` also validates transparent key-equality selection through `hasher_with_transparent_key_equal`; `CumapTraits`/`CumultimapTraits` provide container adapters for generic move tests.
- Dependencies: `oneapi/tbb/concurrent_unordered_map.h` and shared helper suite in `common/concurrent_unordered_common.h`.
- Integration role: exercises the unordered associative API surface and its STL-like modern C++ features while relying on shared helpers for deeper behavioral checks.
- Risks/study notes: this file is thinner than `concurrent_hash_map.cpp`; it verifies API and generic container semantics rather than accessor-heavy internal synchronization behavior. The CTAD block is detailed and useful for constructor signature study.
