## `sources/mold/third-party/tbb/test/common/concepts_common.h`
- Purpose: C++20-only negative/positive test fixture library for TBB concept-constrained APIs. It synthesizes types that intentionally satisfy or violate required signatures, constness, copyability, destructibility, and return types.
- Important symbols: `State` drives overload selection; namespaces like `blocked_range_value`, `range`, `parallel_for_body`, `parallel_reduce_*`, `parallel_scan_*`, `hash_compare`, `rw_mutex`, and flow-graph body helpers expose `Correct`, `No...`, `Wrong...`, `Non...` aliases for test parametrization. `container_range` is the only explicit concept here, checking a TBB range plus iterator/value/grainsize shape.
- Dependencies/integration: pulls many TBB headers (`parallel_pipeline`, `parallel_for_each`, `flow_graph`, `parallel_scan`) plus local `iterator.h`; this is shared test infrastructure for compile-time concept coverage across algorithms, containers, and flow graph nodes.
- Risks/study notes: behavior is gated by `__TBB_CPP20_CONCEPTS_PRESENT`; most logic exists only through `requires`-controlled overload presence, so failures will appear as substitution/concept diagnostics rather than runtime assertions. The `RWMutex` section is especially dense because it models nested `scoped_lock` protocol and trait-constant edge cases.

## `sources/mold/third-party/tbb/test/common/concurrency_tracker.h`
- Purpose: runtime helpers to measure observed parallelism and verify exact/upper-bounded worker concurrency in tests.
- Important symbols: global `ctInstantParallelism`, `ctPeakParallelism`, and thread-local `ctNested`; `ConcurrencyTracker` is RAII that increments only for outermost nested use on a thread. `ExactConcurrencyLevel` uses `SpinBarrier`, `tbb::parallel_for`, `myActiveBodyCnt`, `myUniqueThreadsCnt`, and `myEpoch` to validate exact or bounded concurrency.
- Dependencies/integration: depends on local test macros/utilities plus `oneapi/tbb/parallel_for.h`; intended for scheduler/partitioner tests that need hard assertions about how many tasks ran simultaneously.
- Risks/study notes: shared static/thread-local state means tests must call `Reset()` only when idle; `Serialize` mode exists to avoid interference between simultaneous blocking checks. The namespace closes as `// namespace Harness` but opens as `namespace utils`, so consumers should trust the actual namespace token, not the comment.

## `sources/mold/third-party/tbb/test/common/concurrent_associative_common.h`
- Purpose: main reusable test harness for concurrent associative containers, covering maps/sets, multi/non-multi variants, ranges, heterogeneous lookup, allocator behavior, node handling, move support, and concurrency.
- Important symbols: `AllowMultimapping`, `ValueFactoryBase`/`Value`, `SpecialMapTests`, `SpecialMultiMapTests`, `test_basic_common`, `test_concurrent_common`, `TypeTester`-style helpers, heterogeneous key fixtures (`int_key`, `char_key`, `hash_with_transparent_key_equal`), and exception/move probes (`CountingKey`, `test_insert_by_generic_pair`, `test_exception_on_copy_ctor`).
- Dependencies/integration: aggregates many local test headers (`custom_allocators`, `container_move_support`, `concepts_common`, `node_handling_support`, `containers_common`, etc.) plus `oneapi/tbb/parallel_for.h`; this is the common backbone for both ordered and unordered concurrent container test suites.
- Risks/study notes: many helpers assume standard container API plus TBB-specific `unsafe_*` and `range()` members. The file mixes API conformance tests with concurrency stress, so failures can come from iterator/category assumptions, allocator propagation, or duplicate-key semantics depending on container specialization.

## `sources/mold/third-party/tbb/test/common/concurrent_lru_cache_common.h`
- Purpose: compact helper/preset layer for testing `tbb::concurrent_lru_cache`.
- Important symbols: helper utilities `call_counter`, `cloner`, `map_searcher`, `array_searcher`, and `instance_counter`; preset families `preset_default`, `preset1`, `preset_call_count`, `preset_instance_count`, and `preset_map_instance_count`.
- Dependencies/integration: includes local `test.h`/`utils.h` and `<tbb/concurrent_lru_cache.h>`; presets package a cache instance plus callback/value-source setup so individual tests can focus on eviction and handle semantics.
- Risks/study notes: `instance_counter` tracks shared instance ownership via heap-held counters, so tests can observe cache copies/evictions indirectly. `preset_map_instance_count::is_evicted()` assumes the backing map retains the canonical object and equates “one remaining instance” with eviction from cache history.

## `sources/mold/third-party/tbb/test/common/concurrent_ordered_common.h`
- Purpose: ordered-container extension layer atop `concurrent_associative_common.h`, adding ordering, bound-query, constructor-shape, heterogeneous-compare, and relational-comparison tests.
- Important symbols: `__TBB_TEST_CPP20_COMPARISONS`, `OrderChecker`, `check_container_order`, `test_ordered_methods`, `test_concurrent_order`, `OrderedMoveTraitsBase`, `TransparentLess`, `check_heterogeneous_bound_functions`, and comparison suites for two-way/three-way comparable element types.
- Dependencies/integration: includes `config.h`, `common/concurrent_associative_common.h`, and `test_comparisons.h`; used by concurrent ordered map/set tests to validate sorted iteration and comparator-aware APIs.
- Risks/study notes: multicontainers relax strict-order checking to “not greater” semantics for duplicates. Three-way comparison coverage is compiled only when both comparisons and concepts support macros are enabled.

## `sources/mold/third-party/tbb/test/common/concurrent_priority_queue_common.h`
- Purpose: constructor/API/concurrency test helpers for `tbb::concurrent_priority_queue`.
- Important symbols: `equality_comparison_helpers::toVector`, `QueuePushHelper`, `examine`, `type_tester`, `LessForSmartPointers`, and concurrent stress bodies `FillBody`, `EmptyBody`, `FloggerBody`; global `MAX_ITER`, `push_selector_variants`, and atomic `counter`.
- Dependencies/integration: uses TBB queue and blocked-range headers plus common test utilities; intended to validate ordering after `try_pop`, constructor overloads, move-only element handling, and push/pop races.
- Risks/study notes: `push_selector` rotates among `push`, rvalue `push`, and `emplace`, so failures may isolate forwarding paths rather than heap logic. `EmptyBody` checks monotonic pop order under concurrent consumers using the comparator’s inverse expectation.

## `sources/mold/third-party/tbb/test/common/concurrent_unordered_common.h`
- Purpose: unordered-container extension layer atop `concurrent_associative_common.h`, adding bucket/rehash/load-factor behavior, unordered constructors, heterogeneous lookup via transparent hash/equality, and equality-only comparison tests.
- Important symbols: `__TBB_UNORDERED_TEST`, `degenerate_hash`, `test_unordered_methods`, `UnorderedMoveTraitsBase`, `CustomExamine`, `transparent_key_equality`, `hasher_with_transparent_key_equal`, and `test_reserve_regression`.
- Dependencies/integration: includes `test.h`, `concurrent_associative_common.h`, and `test_comparisons.h`; this is the shared harness for `concurrent_unordered_*` container families.
- Risks/study notes: `CheckNoAllocations` is active here and depends on counting allocators exposing `items_allocated/items_freed`. Bucket inspections use TBB-specific `unsafe_bucket*` APIs, so this file is tightly coupled to the container’s internal bucket interface rather than just standard unordered-container semantics.

## `sources/mold/third-party/tbb/test/common/config.h`
- Purpose: central test-build configuration header that enables preview features and normalizes compiler/platform capability macros for the TBB test suite.
- Important symbols: preview feature defines under `__TBB_CPF_BUILD`, `__TBB_CPP14_GENERIC_LAMBDAS_PRESENT`, `__TBB_GCC_WARNING_IGNORED_ATTRIBUTES_PRESENT`, `MAX_TUPLE_TEST_SIZE`, `MByte`, and `__TBB_TEST_SKIP_AFFINITY`.
- Dependencies/integration: includes `oneapi/tbb/detail/_config.h` and, on FreeBSD, `<sys/param.h>`; nearly every test helper includes this to align feature toggles with the library build.
- Risks/study notes: preview macros are only defined if absent, so external build flags can override them. `MAX_TUPLE_TEST_SIZE` is capped to `__TBB_VARIADIC_MAX`, preventing impossible compile-time tuple tests.

## `sources/mold/third-party/tbb/test/common/container_move_support.h`
- Purpose: heavy-duty move-semantics and exception-safety harness for container tests, especially allocator-sensitive move construction/assignment.
- Important symbols: tracked element types `Foo`/`FooWithAssign`, leak/limit guards (`TrackFooCount`, `TrackAllocatorMemory`, `LimitFooCountInScope`, `LimitAllocatedItemsInScope`), allocator-arena fixtures, `MoveFixture`, `DefaultStatefulFixtureHelper`, and top-level tests like `test_move_constructor`, `test_move_assignment`, `test_ex_move_constructor`.
- Dependencies/integration: depends on `custom_allocators.h`, `state_trackable.h`, and TBB allocator traits; container-specific traits are expected to provide `container_type`, `container_value_type`, iterators, construction helpers, and equality checks.
- Risks/study notes: many assertions distinguish shallow move versus deep move by comparing element addresses before/after. Exception paths intentionally trigger allocation or element-construction failures, so this file is central to ABI-relevant move/allocator guarantees.

## `sources/mold/third-party/tbb/test/common/containers_common.h`
- Purpose: generic container/allocator-traits test helpers shared across container families.
- Important symbols: `test_allocator_traits`, `test_allocator_traits_with_non_movable_value_type`, `test_is_always_equal`, `test_allocator_traits_support`, `NonMovableObject`, and exception probe `ThrowOnCopy`.
- Dependencies/integration: depends on `config.h` and `custom_allocators.h`; verifies that custom allocator propagation flags (`POCCA`, `POCMA`, `POCS`, `is_always_equal`) are respected by container copy/move/swap behavior.
- Risks/study notes: this file extends `std::hash`/`std::equal_to` for reference wrappers, weak pointers, and `ThrowOnCopy`, so tests can instantiate hashed containers with otherwise awkward key types. The non-movable-value test specifically assumes move assignment can still work if allocator propagation permits whole-container transfer.

## `sources/mold/third-party/tbb/test/common/cpu_usertime.h`
- Purpose: platform-specific helper for measuring user CPU time and checking whether idle worker threads are spinning.
- Important symbols: `GetCPUUserTime()`, constants `WAITTIME` and `THRESHOLD`, and `TestCPUUserTime(nthreads, nactive)`.
- Dependencies/integration: uses `config.h`, `utils_report.h`, `utils.h`, `oneapi/tbb/tick_count.h`, plus OS APIs (`GetProcessTimes` on Windows, `getrusage` elsewhere). It is a scheduler-behavior diagnostic, not a general timing utility.
- Risks/study notes: comments explicitly admit Linux data is weak for whole-process worker accounting, so the test may trivially pass there. The logic estimates worker sleep behavior by comparing elapsed wall time and user CPU time after warm-up delays.

## `sources/mold/third-party/tbb/test/common/custom_allocators.h`
- Purpose: allocator testbed providing arena allocators, local/static counting allocators, propagation-aware allocators, and allocator-aware element types.
- Important symbols: `ArenaAllocator`, `LocalCountingAllocator`, `StaticCountingAllocator`, `StaticSharedCountingAllocator`, `AllocatorAwareData`, `PropagatingAllocator` plus aliases (`AlwaysPropagatingAllocator`, `PocmaAllocator`, etc.), and `AlwaysEqualAllocator`/`NotAlwaysEqualAllocator`.
- Dependencies/integration: includes `test.h`, TBB allocator traits, `<memory>`, `<atomic>`, and `<scoped_allocator>`; nearly every container test file relies on these types to observe allocations, propagation, equality semantics, and exception behavior.
- Risks/study notes: counters are global/static for some allocator families, so tests must reinitialize them to avoid bleed-through. `ArenaAllocator::deallocate` validates pointer provenance but does not reclaim space, which is fine for monotonic test scenarios but important when interpreting allocation-count assertions.
