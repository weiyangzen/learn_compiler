## `sources/mold/third-party/tbb/test/conformance/conformance_concurrent_unordered_set.cpp`
- Purpose: conformance coverage for `oneapi::tbb::concurrent_unordered_set` and `concurrent_unordered_multiset`, validating API surface, allocator/member types, heterogeneous lookup, CTAD, node handling, merge, comparisons, move support, and concurrent behavior.
- Important symbols/config: `AllowMultimapping` specializes shared test behavior for multiset; `Allocator` aliases `LocalCountingAllocator`; `CusetTraits`/`CumultisetTraits` adapt generic move/allocator tests; `test_member_types` and `test_deduction_guides` are compile-time heavy and gated by `__TBB_CPP17_DEDUCTION_GUIDES_PRESENT`.
- Dependencies/integration: relies almost entirely on shared conformance helpers from `common/concurrent_unordered_common.h`, `common/utils.h`, allocator/move-test infrastructure, and `oneapi/tbb/concurrent_unordered_set.h`; this file is effectively the set/multiset binding layer for that generic harness.
- Risks/study notes: behavior assertions are mostly delegated, so understanding failures requires following shared helpers; transparent lookup expectations depend on `hasher_with_transparent_key_equal`/`transparent_key_equality`; TODO comments note missing implicit deduction guides for copy/move-plus-allocator constructors.

## `sources/mold/third-party/tbb/test/conformance/conformance_concurrent_vector.cpp`
- Purpose: broad conformance/stress suite for `oneapi::tbb::concurrent_vector`, covering iterator semantics, resizing/capacity, copy/move/allocator behavior, concurrent growth APIs, exception safety, initializer lists, CTAD, comparisons, and move-only element support.
- Important symbols/config: `N = 8192`; core helpers include `TestSequentialFor`, `TestResizeAndCopy`, `TestCapacity`, `TestExceptions`, `TestConcurrentGrowBy`, `TestConcurrentGrowToAtLeastImpl`, and `c_vector_type` traits for shared move/allocator test utilities; exception blocks are guarded by `TBB_USE_EXCEPTIONS`, comparison tests by `__TBB_TEST_CPP20_COMPARISONS`.
- Dependencies/integration: pulls in many shared test modules (`state_trackable`, `container_move_support`, `custom_allocators`, `test_comparisons`, etc.) plus TBB runtime pieces (`parallel_for`, `global_control`, `tick_count`); it is one of the main integration tests for segmented-storage/vector growth invariants under concurrency.
- Risks/study notes: this file encodes many subtle guarantees about partially initialized segments, `grow_by`/`push_back` state transitions, allocator accounting, and failure rollback; several TODOs indicate incomplete exception-path checks (`bad_last_alloc`, duplication cleanup, split tests), so failures may expose evolving implementation details rather than stable API misunderstandings.

## `sources/mold/third-party/tbb/test/conformance/conformance_continue_node.cpp`
- Purpose: conformance tests for flow-graph `continue_node`, especially constructor overloads, body execution/copying, predecessor threshold semantics, broadcast behavior, buffering rules, priority support, and CTAD.
- Important symbols/config: `CONFORMANCE_CONTINUE_NODE` changes generic helper behavior in `conformance_flowgraph.h`; `output_msg` is a constrained `conformance::message` type; `test_deduction_guides_common` enumerates the constructor matrix including `lightweight` and optional node-set forms.
- Dependencies/integration: built entirely on `conformance_flowgraph.h` abstractions and `oneapi::tbb::flow` types; this file specializes the shared graph-node harness to the unique `continue_msg`-triggered execution model.
- Risks/study notes: copy-constructor tests carefully assert that predecessor counts copy but predecessor/successor edges do not; `number_of_predecessors` behavior is sensitive to duplicate `make_edge`/`remove_edge`; tests only exercise visible flow-graph semantics, not scheduler internals.

## `sources/mold/third-party/tbb/test/conformance/conformance_enumerable_thread_specific.cpp`
- Purpose: large conformance/stress suite for `enumerable_thread_specific` and `flattened2d`, spanning scalar/vector locals, copy/move/assignment, iterator semantics, alignment, allocator variants, combine/combine_each, exception safety during construction, and cross-key-policy conversions.
- Important symbols/config: global knobs `MinThread`, `MaxThread`, `REPETITIONS`, `N`, `RANGE_MIN`, `EXPECTED_SUM`; custom payloads include `minimalNComparable`, `ThrowingConstructor`, `FunctorFinit`, `Accumulator`, and `ClearingAccumulator`; alignment checks use internal masks from `oneapi::tbb::detail`.
- Dependencies/integration: integrates TBB parallel algorithms (`parallel_for`, `parallel_reduce`, `parallel_invoke`), allocators, internal `_utils.h`, and many common test helpers; this is a top-level validation of ETS storage, iteration, flattening, and allocator/padding behavior across thread-key modes.
- Risks/study notes: some checks explicitly depend on TBB internals like cache-line sizing and allocator behavior; exception tests may loop until a non-throwing run succeeds; copy/move semantics are exercised both within and across `ets_no_key`/`ets_key_per_instance`, which is likely where subtle regressions appear.

## `sources/mold/third-party/tbb/test/conformance/conformance_flowgraph.h`
- Purpose: shared test harness for multiple flow-graph node conformance files, providing reusable message types, body functors, output collectors, buffering/forwarding/copy/concurrency/prioritization checks, and macro-controlled behavioral adapters.
- Important symbols/config: `conformance::message`, `get_values`, `produce_messages`, `counting_functor`, `dummy_functor`, `wait_flag_body`, `copy_counting_object`, and generic validators like `test_body_exec`, `test_buffering`, `test_forwarding`, `test_priority`, `test_concurrency`, `test_output_input_class`; preprocessor flags like `CONFORMANCE_CONTINUE_NODE`, `CONFORMANCE_INPUT_NODE`, and `CONFORMANCE_MULTIFUNCTION_NODE` alter helper behavior.
- Dependencies/integration: includes `oneapi/tbb/flow_graph.h`, `task_arena`, `global_control`, plus graph/common utility headers; every flow-graph conformance source in this subset depends on it as the central abstraction layer.
- Risks/study notes: static state in helpers (`execute_count`, `wait_flag_body::flag`, `track_first_id_functor::first_id`) means tests assume per-case isolation; macro-conditioned branches make behavior easy to misread unless you track which node file defined which symbol before inclusion.

## `sources/mold/third-party/tbb/test/conformance/conformance_function_node.cpp`
- Purpose: conformance tests for `function_node`, covering constructors, inheritance, rejecting/queueing buffering behavior, copy-body/copy-constructor semantics, broadcast, priorities, concurrency limits, input/output type requirements, CTAD, and `std::invoke` support.
- Important symbols/config: uses `input_msg`/`output_msg` custom message types; `test_deduction_guides_common` enumerates constructor deduction cases; `test_fn_invoke` verifies pointer-to-member function/object bodies when `__TBB_CPP17_INVOKE_PRESENT` is available.
- Dependencies/integration: built on `conformance_flowgraph.h` plus `common/test_invoke.h`; this file is the `function_node` specialization of the generic graph-node harness and complements shared graph reset tests elsewhere.
- Risks/study notes: buffering expectations differ for rejecting vs queueing policies and are delegated through shared helpers; because the body and copy tests use synthetic copy-counting objects, failures often indicate node-body storage/copy semantics rather than functional execution logic.

## `sources/mold/third-party/tbb/test/conformance/conformance_global_control.cpp`
- Purpose: conformance/regression tests for `oneapi::tbb::global_control` and related scheduler lifetime APIs, including stack size, max parallelism, nested/overlapping controls, auto-init behavior, `terminate_on_exception`, and `task_scheduler_handle` lifetime/finalization.
- Important symbols/config: `MB` constant, `RunWorkersLimited`, `TestWorkersConstraints`, `TestAutoInit`, `TestMultipleControls`, and long-jump based terminate testing; several cases are platform/feature gated, including Windows UI exclusions and exception/static-runtime constraints.
- Dependencies/integration: relies on concurrency/CPU-time helpers (`ExactConcurrencyLevel`, `TestCPUUserTime`, `SpinBarrier`, `DummyBody`) plus `parallel_for`; this file validates scheduler-wide control semantics rather than container/node-local behavior.
- Risks/study notes: tests use sleeps and concurrency heuristics to let worker pools quiesce, so they are timing-sensitive by construction; the terminate-on-exception test intentionally uses `setjmp`/`longjmp`, which is noted as destructor-unsafe and therefore brittle.

## `sources/mold/third-party/tbb/test/conformance/conformance_graph.cpp`
- Purpose: graph-level conformance for `oneapi::tbb::flow::graph`, focused on `reset` modes (`rf_reset_protocol`, `rf_clear_edges`, `rf_reset_bodies`) and cancellation semantics across diverse node types.
- Important symbols/config: targeted helpers `test_continue_node_rf_reset_protocol`, `test_input_node_rf_reset_protocol`, `test_functional_nodes_rf_reset_protocol`, `test_buffering_nodes_rf_reset_protocol`, `test_nodes_with_body_rf_reset_bodies`, `test_limiter_node_rf_reset_protocol`, `test_join_node_rf_reset_protocol`.
- Dependencies/integration: uses many node classes from `flow_graph` and shared bodies from `conformance_flowgraph.h`; this file is the integration point that verifies graph-wide state reset behavior across node families covered separately in node-specific tests.
- Risks/study notes: `rf_reset_protocol` checks are easy to misunderstand because some bodies intentionally do not run until pending work drains after reset; `graph cancel` explicitly verifies buffered message dropping in a serial `function_node`, so semantics are scheduler-visible rather than purely structural.

## `sources/mold/third-party/tbb/test/conformance/conformance_indexer_node.cpp`
- Purpose: conformance tests for `indexer_node`, covering broadcast, buffering under rejection, runtime tagging behavior, copy construction, inheritance, and output type shape.
- Important symbols/config: `my_indexer_type = indexer_node<int, float, input_msg>` and `my_output_type`; tests use `tagged_msg` APIs like `tag()`, `is_a<T>()`, and `cast_to<T>()`/`oneapi::tbb::flow::cast_to<T>()`.
- Dependencies/integration: depends on `conformance_flowgraph.h` for message helpers and receiver extraction; it exercises multi-input flow-graph dispatch semantics and variant-like output typing.
- Risks/study notes: copy-constructor checks explicitly assert that queued messages in input ports are not cloned; buffering test uses a downstream `limiter_node` with zero capacity, so dropped-message behavior is intentional and observable only through `try_get`.

## `sources/mold/third-party/tbb/test/conformance/conformance_input_node.cpp`
- Purpose: conformance tests for `input_node`, validating inheritance, body copying, copy construction, forwarding/buffering, repeated body execution until `flow_control::stop`, CTAD, serial concurrency, output copyability, and internal buffering discipline.
- Important symbols/config: `CONFORMANCE_INPUT_NODE` changes shared helper behavior; `output_msg` uses fully copyable `conformance::message`; `input_node_counter` and `function_node_counter` encode the “call body only when internal buffer is empty” requirement.
- Dependencies/integration: built on `conformance_flowgraph.h`; integrates `function_node` and `global_control` in the final buffering-discipline test to force serial scheduling and make body-call counts observable.
- Risks/study notes: forwarding test expects exactly `5` outputs because `counting_functor` with `flow_control` stops after `N` successful emissions but runs `N+1` times; the last test is a subtle producer/consumer protocol check rather than simple throughput validation.

## `sources/mold/third-party/tbb/test/conformance/conformance_join_node.cpp`
- Purpose: conformance tests for `join_node` across queueing, reserving, key-matching, and tag-matching policies, plus inheritance, copy construction, `input_ports()` typing, CTAD, and `std::invoke` behavior for key extractors.
- Important symbols/config: `my_input_tuple = std::tuple<int, float, input_msg>`; custom `get_values` handles tuple extraction; `MyHash` supplies `hash`/`equal` for `key_matching`; invoke tests use `test_invoke::SmartID` with member function/object key extractors.
- Dependencies/integration: uses shared flowgraph harness plus `common/test_invoke.h`; integrates with other nodes (`function_node`, `continue_node`, `write_once_node`) to test tuple formation and downstream consumption.
- Risks/study notes: queueing-policy assertions depend on FIFO order across independent input ports and on whether a successor accepts tuples; key/tag matching tests only verify successful matching, not collision or unmatched retention beyond the visible scenarios.

## `sources/mold/third-party/tbb/test/conformance/conformance_limiter_node.cpp`
- Purpose: conformance tests for `limiter_node`, focusing on threshold-based admission, broadcast, rejection/no-buffering, copy-constructor semantics, inheritance, and decrementer port behavior for typed counters and `continue_msg`.
- Important symbols/config: `input_msg` is copyable to support queue-node sinks; `limiter_node<int, int>` and `limiter_node<int, long long>` exercise decrement arithmetic and overflow-adjacent cases; the `decrementer()` tests cover negative deltas, reopen/close cycles, and message counting.
- Dependencies/integration: depends on `conformance_flowgraph.h` shared helpers and plain `flow_graph` nodes (`queue_node`, `make_edge`); this file isolates the flow-control semantics later reused in graph-reset tests.
- Risks/study notes: decrementer behavior is intentionally nontrivial, especially with large unsigned thresholds and signed decrement types; the copy-constructor test confirms that threshold state, not just constructor parameter, matters for observable behavior.

## `sources/mold/third-party/tbb/test/conformance/conformance_multifunction_node.cpp`
- Purpose: conformance tests for `multifunction_node`, covering rejecting policy, priorities, concurrency limits, constructors, copy construction/body copying, broadcast via output ports, inheritance, input/output type requirements, and `std::invoke` execution.
- Important symbols/config: `CONFORMANCE_MULTIFUNCTION_NODE` changes helper behavior; `output_msg` is deliberately non-copy-assignable to tighten API assumptions; `output_ports()` typing and member-function-body invoke semantics are explicitly tested.
- Dependencies/integration: built on `conformance_flowgraph.h` and `common/test_invoke.h`; integrates with `buffer_node` and output-port utilities to validate tuple-of-ports semantics specific to multifunction nodes.
- Risks/study notes: unlike `function_node`, sender inheritance is not asserted directly here because the sender surface is port-based; output-copyability checks are routed through tuple ports, so debugging usually requires reading both this file and the shared helper logic.

## `sources/mold/third-party/tbb/test/conformance/conformance_mutex.cpp`
- Purpose: umbrella conformance suite for oneTBB mutex types, covering basic lockable/shared-lockable behavior, try-acquire paths, reader/writer state transitions, null-mutex semantics, speculative mutex variants, and ISO-wrapper compatibility.
- Important symbols/config: all actual logic is delegated through `conformance_mutex.h` helpers such as `GeneralTest`, `TestTryAcquire`, `TestReaderWriterLock`, `TestRWStateMultipleChange`, `TestNullMutex`, and ISO adapter `TBB_MutexFromISO_Mutex`; speculative mutex coverage is disabled under ThreadSanitizer.
- Dependencies/integration: includes the concrete mutex headers (`spin_mutex`, `mutex`, `rw_mutex`, `queuing_*`, `null_*`) and shared mutex test infrastructure from `conformance_mutex.h`; it is the top-level matrix that binds each mutex implementation to the same behavioral contract.
- Risks/study notes: this file itself contains little bespoke logic, so failures likely originate in shared helper expectations or mutex-specific implementations; sanitizer gating for speculative locks is significant because those paths intentionally avoid race-detector-hostile transaction semantics.
