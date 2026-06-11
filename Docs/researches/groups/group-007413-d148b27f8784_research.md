## `sources/mold/third-party/tbb/test/common/dummy_body.h`
Provides minimal synthetic work for timing/concurrency tests. `utils::doDummyWork(std::size_t)` spins on a `volatile` loop to resist optimization, and `utils::DummyBody` exposes both `operator()(int)` and `operator()()` so it can fit different TBB APIs. Dependency surface is tiny (`config.h`, `<cstddef>`); the main risk is that busy-wait duration is platform/compiler dependent, so tests using it are approximate rather than stable performance measurements.

## `sources/mold/third-party/tbb/test/common/exception_handling.h`
Central exception/cancellation harness for TBB tests. It declares many global counters/flags (`g_ExceptionsThrown`, `g_ExceptionCaught`, `g_ExceptionInMaster`, `g_SolitaryException`, `g_PipelinesStarted`, etc.), `eh_test_observer` for tracking actual worker entry/exit, `ResetEhGlobals`, throwing helpers, `TRY`/`CATCH`/`ASSERT_EXCEPTION` macros, `WaitUntilConcurrencyPeaks`, and cancellation helpers (`Cancellator`, `RunCancellationTest`). It depends on TBB tasking APIs, `concurrency_tracker.h`, doctest macros, and compile-time switches like `TBB_USE_EXCEPTIONS`, `UTILS_EXCEPTION_HANDLING_SIMPLE_MODE`, `USE_TASK_SCHEDULER_OBSERVER`; the main study point is that behavior is heavily stateful and macro-driven, with many namespace-scope definitions that would be ODR-sensitive if included in multiple translation units.

## `sources/mold/third-party/tbb/test/common/fp_control.h`
Abstracts floating-point environment manipulation for tests across x86, ARM, and generic platforms. Important pieces are rounding/SSE mode constants, `GetRoundingMode`, `SetRoundingMode`, `GetSseMode`, `SetSseMode`, `SetFPMode`, `SetNextFPMode`, and RAII wrapper `FPModeContext`. It integrates with low-level TBB machine support via `tbb::detail::d1::cpu_ctl_env`; risk areas are architecture-specific assumptions, direct control-word manipulation, and platform divergence in what “SSE mode” means or whether peak parity checks are meaningful.

## `sources/mold/third-party/tbb/test/common/graph_utils.h`
Large shared harness for flow-graph tests. It supplies type converters, multifunction emit helpers, executor/functor templates with concurrency accounting, fake receivers/senders, reset/reserving-node/lightweight-execution test helpers, and many globals used to coordinate graph behavior (`serial_fn_state0`, `g_body_count`, `g_lightweight_count`, etc.). Dependencies are broad: `flow_graph`, `task`, `null_rw_mutex`, concurrent containers, `spin_barrier`, threads/condition variables; risks are high complexity, namespace-scope mutable state, raw `new/delete` in mapped receivers, and subtle dependence on exact flow-graph semantics/cancellation timing.

## `sources/mold/third-party/tbb/test/common/initializer_list_support.h`
Generic test helpers for containers that should support `std::initializer_list`. Core entry points are `test_ctor`, `test_assignment_operator`, optional strategy structs (`SkippedTest`, `TestAssignMethod`, `TestInsertMethod`), and `test_initializer_list_support*` wrappers. It depends only on standard containers/type traits plus doctest macros from `config.h`; study note: it intentionally separates “assign” and “special” operations so tests can opt out for container APIs that do not provide all initializer-list overloads.

## `sources/mold/third-party/tbb/test/common/inject_scheduler.h`
Build-time injection header that directly includes internal TBB implementation files for white-box tests. It sets internal macros like `__TBB_BUILD` and `__TBB_SOURCE_DIRECTLY_INCLUDED`, optionally redefines `private`/`protected` as `public`, and includes selected source files such as `dynamic_link.cpp`, `concurrent_monitor.h`, `rml_tbb.cpp`, plus Windows-only `semaphore.cpp`. Integration role is test-only linkage against internals; the obvious risk is brittleness to source layout, private API changes, and macro pollution.

## `sources/mold/third-party/tbb/test/common/iterator.h`
Implements custom iterator types used to validate algorithm acceptance of different iterator categories. `utils::InputIterator` is the most interesting: it tracks an epoch via shared atomic state and asserts on invalid copies/dereferences/increments to model single-pass semantics; `ForwardIterator`, `RandomIterator`, and `ConstRandomIterator` provide lighter wrappers over raw pointers. Dependencies are allocator traits, atomics, and `utils_assert`; main risk is manual lifetime management in `InputIterator` and the absence of full standard-iterator surface beyond what tests need.

## `sources/mold/third-party/tbb/test/common/memory_usage.h`
Cross-platform memory-usage and THP inspection helpers for tests. `utils::GetMemoryUsage` reads Windows process counters, Linux `/proc/self/status`, or macOS Mach task info; `UseStackSpace` recursively consumes stack; Unix-only helpers inspect transparent huge page state via `parseFile` utilities from tbbmalloc sources. Integration is diagnostic rather than algorithmic; risks are OS-specific parsing assumptions, partial platform support, and reliance on procfs/sysfs file formats.

## `sources/mold/third-party/tbb/test/common/node_handling_support.h`
Reusable conformance harness for associative container node-handle APIs and merge behavior. It checks node-handle traits, getters/setters, swap/move behavior, `insert` overloads, `unsafe_extract`, merge permutations between unique/multi containers, and concurrent `merge` from many source tables. It depends on externally supplied traits/adapters (`AllowMultimapping`, `Value`) and `utils::NativeParallelFor`; the main study point is that it targets C++17 node-handle semantics abstractly, but assumes containers expose nonstandard `unsafe_extract`.

## `sources/mold/third-party/tbb/test/common/parallel_for_each_common.h`
Shared stress/conformance logic for `tbb::parallel_for_each`. It defines tracked payload type `value_t`, recursive task-count model `FindNumOfTasks`, many body variants covering by-value/reference/volatile/rvalue and feeder/non-feeder signatures, iterator/container-based test helpers, and explicit move-semantics tests using `utils::Movable`. Dependencies include TBB `parallel_for_each`, global control, custom iterators, and several common utilities; risk areas are many globals (`g_tasks_expected`, `g_tasks_observed`, `g_values_counter`) and the fact that expected counts are derived recursively, so overflow or setup mistakes would silently invalidate many tests.

## `sources/mold/third-party/tbb/test/common/parallel_invoke_common.h`
Template metaprogramming support for `parallel_invoke` tests. `generate_tuple*` builds tuples of functors at compile time, `invoke_tree` recursively creates multi-level invoke trees with `DummyBody` work at leaves, and `parallel_invoke_call` dispatches a generated tuple optionally with `task_group_context`. Dependencies are small (`parallel_invoke`, `dummy_body.h`); study note: this file is mostly about scalable functor generation rather than assertions, so it is intended to be used by higher-level tests.

## `sources/mold/third-party/tbb/test/common/parallel_reduce_common.h`
Thin invocation adapters for `parallel_reduce` and `parallel_deterministic_reduce`. It normalizes overload differences between body-based APIs and functional APIs, and adds `utils_default_partitioner` as a tag meaning “call the overload with no explicit partitioner.” Dependencies are straightforward TBB headers and test utilities; the key integration role is reducing duplication in conformance suites, with low inherent risk beyond minor naming inconsistency (`partiotioner` typo).

## `sources/mold/third-party/tbb/test/common/range_based_for_support.h`
Small helpers for validating range-based `for` support and accumulation semantics. `range_based_for_accumulate` overloads operate on container values or an explicitly provided `ValueType`, `gauss_summ_of_int_sequence` gives closed-form sums, and `UnifiedSummer` / `pair_second_summer` support both plain values and pair-like containers. It has no TBB dependency here besides `config.h`; study note: intended for container API conformance, especially maps where only `second` contributes.

## `sources/mold/third-party/tbb/test/common/rwm_upgrade_downgrade.h`
Concurrency test scaffold for reader-writer mutex upgrade/downgrade semantics. Global atomic `Count` is incremented inside `Hammer<RWMutex>`, which acquires a read lock, attempts `upgrade_to_writer`, mutates `Count`, then `downgrade_to_reader`; `test_rwm_upgrade_downgrade` runs this across `utils::MinThread..MaxThread`. Dependencies are `test.h`, `utils.h`, and an RW mutex type with TBB-like `scoped_lock`; risk is test fragility if mutex implementations differ in upgrade semantics or starvation behavior.

## `sources/mold/third-party/tbb/test/common/spin_barrier.h`
Provides spin-wait primitives and a reusable barrier/semaphore hybrid for tests. `SpinWaitWhile*` escalates from pause to yield to sleep, `WaitWhileEq` adapts that as a callback, and `SpinBarrier` tracks threads/epochs/lifetime guard with customizable wait/open callbacks. It depends on low-level machine pause helpers and TBB tick support; the main risk is subtle lock-free correctness, especially around `myLifeTimeGuard` and one-shot (`throwaway`) semantics.

## `sources/mold/third-party/tbb/test/common/state_trackable.h`
Implements objects that record lifecycle state transitions for conformance tests. `StateTrackableBase::State` updates global counters in `StateTrackableCounters::counters`, while `StateTrackable<AllowZeroInitialized>` models direct/default/copy/move init, assignments, moved-from, and destruction with checks via doctest fast assertions. Integration role is verifying container/algorithm object-lifetime behavior; risks are global mutable counters and namespace-scope definitions (`counters`, `state_initialized`) that are header-defined.

## `sources/mold/third-party/tbb/test/common/test.h`
Minimal doctest integration header for the whole test harness. It selects `DOCTEST_CONFIG_IMPLEMENT_WITH_MAIN` unless already implementing doctest elsewhere, maps `TBB_USE_EXCEPTIONS` to doctest exception configuration, and defines `CHECK_FAST` / `CHECK_FAST_MESSAGE` wrappers. This is foundational infrastructure: any file using doctest macros or `TBB_TEST_THROW` depends on it.

## `sources/mold/third-party/tbb/test/common/test_comparisons.h`
Comparison-conformance helpers for two-way and three-way comparable types. It offers generic test functions for equality/order results, synthetic types `TwoWayComparable`, `ThreeWayComparable`, `ThreeWayComparableOnly`, `LessComparableOnly`, plus post-check functions that verify which operators were actually invoked. Dependencies are `test.h` and optionally `<compare>` under `__TBB_TEST_CPP20_COMPARISONS`; main study note is that it tests both semantic correctness and operator-selection strategy.

## `sources/mold/third-party/tbb/test/common/test_follows_and_precedes_api.h`
Preview-feature helper for flow-graph `follows(...)` and `precedes(...)` APIs. It classifies node kinds via `testing_method_follows/precedes`, then uses `edge_checker_*` specializations to validate predecessor/successor edge creation semantics across standard nodes, multifunction nodes, overwrite/write-once nodes, and join nodes. It is guarded by `__TBB_PREVIEW_FLOW_GRAPH_NODE_SET`; risk is tight coupling to exact per-node forwarding policy and preview API availability.

## `sources/mold/third-party/tbb/test/common/test_invoke.h`
Helpers for verifying TBB components use `std::invoke`-compatible call patterns. `SmartRange` wraps `blocked_range` and exposes `increase`, `reduction`, and `scan`; `SmartID` provides member functions for port/gateway submission and an observable `operate()` hook; `SmartValue` is a small arithmetic wrapper. The visible design is intentionally member-function heavy so tests can pass pointers-to-members into TBB algorithms/nodes.

## `sources/mold/third-party/tbb/test/common/test_join_node_multiple_predecessors.h`
Specialized regression helper for `join_node` behavior with multiple predecessor rewiring. `twist_join_connections` deliberately creates and removes edges in a tricky order, `connect_join_via_make_edge` and preview-only `*_via_follows/precedes` build alternative graph constructions, and `run_and_check`/`test` verify message production before and after edge removal. Integration role is narrow but important: it targets edge bookkeeping correctness, especially around port-0 overloads.

## `sources/mold/third-party/tbb/test/common/tls_limit.h`
RAII utility that exhausts most TLS/FLS keys so tests can run under constrained thread-local-storage conditions. `LimitTLSKeysTo` allocates up to `LIMIT` keys, frees back down to `keep_keys`, and releases the remainder in the destructor, with Windows and pthread implementations. Dependencies are OS TLS APIs and `config.h`; primary risk is invasive process-global resource consumption, so it is only suitable for isolated tests.

## `sources/mold/third-party/tbb/test/common/utils.h`
Core shared utility layer for the TBB tests. It includes thread-range constants, `NativeParallelFor`, `median`, `FastRandom`, iterator category detection traits, zero-fill, lifetime/move helpers (`NoAfterlife`, `NoAssign`, `NoCopy`, `Movable`, `MoveOnly`, `LifeTrackableObject`), generic comparators, blocked-range helpers, and small math/sleep utilities. This file integrates nearly everywhere; risks are broad scope, many inline/header-defined entities, and test-focused semantics that are intentionally stricter than production-library utilities.

## `sources/mold/third-party/tbb/test/common/utils_assert.h`
Custom fatal assertion support outside doctest’s regular control flow. `utils::ReportError` prints a call stack, reports the failed expression/message, flushes output, and aborts (or breaks into CRT debug on MSVC), while `ASSERT`/`ASSERT_CUSTOM` macros route failures here. Integration role is for harness invariants where continuing the test is unsafe; study note: unlike doctest `REQUIRE`, this is process-fatal.

## `sources/mold/third-party/tbb/test/common/utils_concurrency_limit.h`
Platform-specific helpers for choosing/test-driving concurrency levels and affinity. It exposes `concurrency_range`, process/thread affinity limiters, per-thread pinning (`thread_pinner`, `pinning_observer`), and Unix thread-priority probes/guards. Dependencies include TBB task arena/observer/ETS plus extensive OS APIs; risk is high portability sensitivity and privileged-operation failure for affinity/priority changes.

## `sources/mold/third-party/tbb/test/common/utils_dynamic_libs.h`
Dynamic-library loading helpers for tests that inspect runtime linkage. It computes platform/debug-specific library names (`MALLOCLIB_NAME1/2`, `TEST_LIBRARY_NAME`), wraps `LoadLibrary`/`dlopen` and `FreeLibrary`/`dlclose`, and provides typed symbol lookup with `GetAddress`. It is active only under `__TBB_DYNAMIC_LOAD_ENABLED`; study note: ABI-facing details here are the constructed library names and symbol-resolution behavior across OSes.

## `sources/mold/third-party/tbb/test/common/utils_env.h`
Small environment-variable wrapper layer. `utils::SetEnv` dispatches to `setenv`, `_putenv_s`, or legacy `_putenv` construction depending on platform/toolchain, and `GetEnv` wraps `std::getenv` while blocking Win8UI. Integration role is test setup/teardown around environment-sensitive TBB features; risk is process-global side effects and OS-specific semantics.

## `sources/mold/third-party/tbb/test/common/utils_report.h`
Low-level reporting and stack-trace support. It defines `REPORT`/`TRACENL`, a `Tracer` with optional prefix/newline handling, a default `TBBReporter`, and `print_call_stack()` implementations for glibc/Apple, Sun, and some Windows toolchains. This is diagnostic plumbing used by assertions and test helpers; main risk is platform-conditional complexity and static global tracer state.

## `sources/mold/third-party/tbb/test/common/utils_yield.h`
Tiny portability shim for `yield()`. On platforms with broken `std::this_thread::yield` under libstdc++, it falls back to `sched_yield`; otherwise it re-exports `std::this_thread::yield` into `utils`. It is intentionally minimal but widely reused in spin/cancellation helpers.

## `sources/mold/third-party/tbb/test/common/vector_types.h`
Test support for SIMD/vector-type safety, especially stack alignment and copy/assignment behavior. `ClassWithVectorType<Mvec>` stores arrays of vector registers and uses stack temporaries in ctor/assignment/dtor paths to force aligned loads/stores; optional aliases and feature probes expose `ClassWithAVX`, `ClassWithSSE`, and `have_AVX()`. Integration role is ABI/codegen-sensitive testing; risks are compiler- and architecture-specific assumptions plus direct use of intrinsic types.

## `sources/mold/third-party/tbb/test/conformance/conformance_allocators.cpp`
Conformance tests for `cache_aligned_allocator`, `tbb_allocator`, and optionally `cache_aligned_resource` via PMR. Test cases cover allocator concept requirements, `max_size`, equality, exception behavior, thread safety, `tbb_allocator::allocator_type()`, and PMR compatibility through shared helpers in `allocator_test_common.h` / `allocator_stl_test_common.h`. Integration role is public-API validation; study note: visible logic here is mostly orchestration around reusable allocator test suites.

## `sources/mold/third-party/tbb/test/conformance/conformance_arena_constraints.cpp`
Conformance coverage for `task_arena::constraints` and topology discovery. Under `__TBB_HWLOC_VALID_ENVIRONMENT` it checks NUMA-aware arenas execute tasks, validates `info::numa_nodes()` against `system_info`, and optionally verifies hybrid core-type traversal; without HWLOC it asserts the fallback single-node `-1` contract and default concurrency. Dependencies come from `common_arena_constraints.h` and TBB info/task_arena APIs; risk is environment sensitivity, especially hardware topology availability.

## `sources/mold/third-party/tbb/test/conformance/conformance_async_node.cpp`
Comprehensive conformance tests for `flow::async_node`. It verifies constructors (including lightweight and priority forms), buffering, priority ordering, copy construction, body execution, inheritance, broadcast behavior, concurrency limits, body copying, rejecting policy, input/output type requirements, external-activity submission via gateway reserve/release, and C++17 `std::invoke` support using `test_invoke::SmartID`. Integration role is direct public-API validation; notable risk/study point is the explicit thread launched inside one test, which exercises external asynchronous completion rather than purely internal graph execution.

## `sources/mold/third-party/tbb/test/conformance/conformance_blocked_nd_range.cpp`
Conformance tests for generic `blocked_nd_range`. It defines an abstract value type supporting only the operations the range concept needs, recursive `range_utils` for N-dimensional data initialization/increment/validation/splitting checks, serial constructor/interface tests, parallel traversal tests using nested arrays, and proportional-split validation. Dependencies are `blocked_nd_range`, `parallel_for`, global control, and common utilities; study note: the recursive helper structure mirrors the dimensional API and is the key logic to understand.

## `sources/mold/third-party/tbb/test/conformance/conformance_blocked_range.cpp`
Basic conformance tests for 1-D `blocked_range`. `SerialTest` exhaustively checks empty/divisible/size/split behavior with an abstract value type, `ParallelTest` uses `parallel_for` to strike a global byte array exactly once per covered element, and separate cases verify proportional splitting and C++17 deduction guides. Integration role is foundational range semantics validation; main risk is heavy reliance on global `Array` size and exhaustive loops for coverage.

## `sources/mold/third-party/tbb/test/conformance/conformance_blocked_range2d.cpp`
Equivalent conformance coverage for `blocked_range2d`. It uses tag-distinguished abstract row/column value types to ensure the API preserves type separation, then validates serial emptiness/divisibility/splitting semantics, parallel coverage over a 2-D byte array, proportional splitting, and deduction guides. Study note: split validation explicitly accounts for whichever dimension the implementation chooses to split.

## `sources/mold/third-party/tbb/test/conformance/conformance_blocked_range3d.cpp`
3-D analogue of the blocked-range conformance tests. Tagged abstract page/row/column types prevent accidental interchange, `SerialTest` checks the richer splitting cases, `ParallelTest` marks a 3-D array, and dedicated cases cover proportional splitting and deduction guides. Integration role is public API validation for higher-dimensional iteration spaces; risk is mainly combinatorial complexity in the serial split checks.
