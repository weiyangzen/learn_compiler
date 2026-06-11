## `sources/mold/third-party/tbb/test/tbb/test_flow_graph_whitebox.cpp`
- Purpose: white-box regression/spec test for many `tbb::flow` nodes, focused on edge direction, predecessor/successor caches, `graph::reset`, `rf_clear_edges`, inactive-graph behavior, and `try_put_and_wait`-adjacent execution ordering.
- Important symbols/configuration: `#define private public` / `protected public` exposes internals from `tbb/flow_graph.h`; helpers like `TestSplitNode`, `TestBufferingNode`, `TestContinueNode`, `TestFunctionNode`, `TestJoinNode`, `TestLimiterNode`, `TestMultifunctionNode`, `TestIndexerNode`, `TestSequencerNode`, `TestInputNode`; many checks inspect members such as `my_successors`, `my_predecessors`, `my_current_count`, `my_threshold`.
- Dependencies: `common/test.h`, `common/utils.h`, `common/spin_barrier.h`, `common/graph_utils.h`, plus public TBB headers and internal-state assumptions from the flow-graph implementation.
- Integration role: this is a high-value ABI/behavior guard for mold’s vendored oneTBB copy because it asserts concrete internal invariants across node types, cancellation, reset modes, and inactive-graph semantics.
- Risks: extremely implementation-coupled; races are acknowledged in comments around rejecting `function_node`; tests depend on scheduler timing, explicit spinning, and private member names, so upstream internal refactors can break tests without changing public API.
- Study notes: the recurring pattern is “attach edge, force forwarding/reservation/reversal, inspect caches, then `reset` vs `reset(rf_clear_edges)`”; the inactive-graph cases near the end are especially useful for understanding deferred/non-propagating behavior.

## `sources/mold/third-party/tbb/test/tbb/test_function_node.cpp`
- Purpose: black-box coverage for `tbb::flow::function_node` across bounded concurrency, buffering vs rejecting policy, unlimited mode, body copying/reset, concept constraints, follows/precedes preview API, and `try_put_and_wait`.
- Important symbols/configuration: `buffered_levels`, `concurrency_levels`, `unlimited_concurrency`, `buffered_levels_with_copy`, `test_function_node_with_continue_msg_as_input`, preview-gated `test_try_put_and_wait_*`; constants `N=100`, `MAX_NODES=4`; `inc_functor` validates `copy_body` and `rf_reset_bodies`.
- Dependencies: TBB flow graph, `spin_rw_mutex`, `global_control`, and extensive harness support from `common/graph_utils.h`, `common/test_follows_and_precedes_api.h`, and `common/concepts_common.h`.
- Integration role: validates the core execution contract of one of the most widely used flow-graph nodes, including sender/receiver fan-in/out and scheduler-sensitive saturation behavior.
- Risks: many tests assume exact counts and specific ordering under serial/unlimited modes; preview sections are compile-time feature gated and may drift with upstream semantic changes; some coverage relies on harness internals rather than end-user scenarios.
- Study notes: the file is structured around policy classes; bounded `rejecting` tests emphasize saturation and predecessor pulling, while buffered tests emphasize message retention and body-copy/reset semantics.

## `sources/mold/third-party/tbb/test/tbb/test_fuzzing.cpp`
- Purpose: libFuzzer entrypoint for environment-variable handling paths.
- Important symbols/configuration: `LLVMFuzzerTestOneInput`; randomizes a fixed set of env vars including `INTEL_ITTNOTIFY_GROUPS`, `KMP_FOR_TCHECK`, `TBB_ENABLE_SANITIZERS`, `TBB_VERSION`; invokes `std::system(CMD)` and traps on nonzero exit.
- Dependencies: LLVM’s `FuzzedDataProvider`; platform split between `_putenv_s` and `setenv`; external `CMD` macro must be supplied by the fuzzing build.
- Integration role: lightweight fuzz harness for process-start/config parsing behavior rather than pure library APIs.
- Risks: execution depends on external command wiring and process environment; failures are coarse (`__builtin_trap()`), and side effects are process-global, so isolation matters.
- Study notes: coverage value is in the env-var corpus, not in data-shape complexity; this is a harness stub, not a self-contained behavioral test.

## `sources/mold/third-party/tbb/test/tbb/test_global_control.cpp`
- Purpose: tests scheduler lifetime control via `tbb::task_scheduler_handle`, `tbb::finalize`, auto-init interactions, blocking termination, and exception behavior.
- Important symbols/configuration: RAII helper `task_scheduler_handle_guard`; namespace `TestBlockingTerminateNS`; `TestMultpleWaitBody`, `TestExceptions`, `TestTerminationAndAutoinit`; regression tests for reference decrease and concurrent handle destruction.
- Dependencies: `tbb/global_control.h`, `parallel_for`, `task_group`, `task_arena`, plus concurrency helpers in `common/utils_concurrency_limit.h` and barriers in `common/spin_barrier.h`.
- Integration role: protects low-level scheduler attach/finalize semantics that affect embedding, external-thread usage, and teardown safety.
- Risks: highly timing-sensitive and thread-count-sensitive; exception coverage is conditional on `TBB_USE_EXCEPTIONS`; one path is disabled on Emscripten and another notes a single-threaded arena leak issue.
- Study notes: the central behavioral distinction is whether the scheduler was auto-initialized or explicitly attached; `finalize(..., std::nothrow)` returning `true/false` is treated as an observable contract.

## `sources/mold/third-party/tbb/test/tbb/test_handle_perror.cpp`
- Purpose: direct test of internal error-reporting path `tbb::detail::r1::handle_perror`.
- Important symbols/configuration: forces `__TBB_NO_IMPLICIT_LINKAGE`, includes internal sources `assert_impl.h` and `exception.cpp`, and overrides `tbb::detail::r1::terminate_on_exception()` to return `false`.
- Dependencies: internal oneTBB implementation files and `oneapi/tbb/detail/_exception.h`; relies on `errno`/`strerror`.
- Integration role: validates thrown `std::runtime_error` formatting from internal perror-style exception generation.
- Risks: directly compiling `.cpp` implementation files into the test is brittle and tightly bound to upstream internal layout; exception-only coverage behind `TBB_USE_EXCEPTIONS`.
- Study notes: this is an internal-linkage/unit-style test, not a public API test; useful when tracking how vendored TBB surfaces OS errors.

## `sources/mold/third-party/tbb/test/tbb/test_hw_concurrency.cpp`
- Purpose: verifies that constructing various TBB globals does not implicitly initialize the scheduler or lock in an undesired default concurrency.
- Important symbols/configuration: guarded by `!__TBB_TEST_SKIP_AFFINITY`; declares many global TBB containers, allocators, mutexes, ranges, and utilities; single test checks `utils::limit_number_of_threads` and `this_task_arena::max_concurrency()`.
- Dependencies: large swath of TBB headers plus affinity/concurrency helpers from `common/utils_concurrency_limit.h`.
- Integration role: startup-safety regression test for library objects that may exist at static initialization time in real applications.
- Risks: platform/affinity dependent; if thread-limiting primitives behave differently on an environment, the test may fail even when library semantics are otherwise acceptable.
- Study notes: the interesting part is not the runtime logic but the static global declarations, which intentionally exercise constructors before any explicit scheduler init.

## `sources/mold/third-party/tbb/test/tbb/test_implicit_linkage_on_windows.cpp`
- Purpose: validates Windows implicit linkage by forcing a real library symbol reference.
- Important symbols/configuration: uses `TBB_runtime_interface_version()` and compares against `TBB_INTERFACE_VERSION`.
- Dependencies: `tbb/version.h` and the Windows implicit-link setup from the library/toolchain.
- Integration role: packaging/linkage sanity test for Windows builds of vendored TBB.
- Risks: only meaningful on Windows toolchains; very narrow scope, so it detects linkage/version mismatch but not deeper runtime issues.
- Study notes: this is essentially a smoke test for pragma-based/default-library linkage behavior.

## `sources/mold/third-party/tbb/test/tbb/test_indexer_node.cpp`
- Purpose: broad correctness test for `tbb::flow::indexer_node`, covering serial/parallel delivery, multi-port fan-in, follows/precedes preview API, deduction guides, and `try_put_and_wait`.
- Important symbols/configuration: constants `Count`, `MaxPorts`, `MaxNInputs`; recursive templates `input_node_helper`, `serial_queue_helper`, `generate_test`; `outputCheck` matrix records per-port/per-value coverage; `test_deduction_guides` and preview-gated APIs expand compile-time coverage.
- Dependencies: `tbb/flow_graph.h` plus harness headers `common/utils_assert.h` and `common/test_follows_and_precedes_api.h`.
- Integration role: stresses the tagged-union output behavior of `indexer_node` across arities and input types, which is relevant for flow-graph dispatch composition.
- Risks: uses global mutable test state (`outputCheck`, `all_input_nodes`, `last_index_seen`); ordering assumptions differ between serial and parallel paths; large template surface can produce heavy compile times/object size.
- Study notes: the key invariant is that each output carries the correct `tag()` and value mapping back to its originating port; the helper recursion mirrors the node’s variadic port structure.

## `sources/mold/third-party/tbb/test/tbb/test_input_node.cpp`
- Purpose: tests `tbb::flow::input_node` push, push-pull interaction with accepting/rejecting successors, copy construction, reset semantics, follows/precedes preview API, and body/output concept constraints.
- Important symbols/configuration: custom `test_push_receiver`, `my_input_body`, `function_body`; `test_single_dest` checks delivery counts; `test_reset` distinguishes `reset()` from `reset(rf_reset_bodies)` for active vs inactive sources; `N=1000`.
- Dependencies: flow-graph headers and test utilities/assert/concepts helpers.
- Integration role: documents and guards the unusual lifecycle of `input_node`, especially its explicit `activate()` model and body-state reuse/reset rules.
- Risks: reset behavior is subtle and easy to misunderstand; tests depend on body state persisting unless `rf_reset_bodies` is used; copy semantics are exercised but only at a basic behavioral level.
- Study notes: the most important takeaway is that plain `reset()` does not rewind the body state, while `rf_reset_bodies` does; the file’s assertions make that distinction concrete.

## `sources/mold/third-party/tbb/test/tbb/test_intrusive_list.cpp`
- Purpose: validates internal intrusive list implementations and iterator/erase/remove behavior.
- Important symbols/configuration: `intrusive_list_node`; test item types using inherited node base and member-node layouts; aliases `intrusive_list1/2/3`; `VerificationBase` canary detects memory corruption; `NumElements = 256 * 1024`.
- Dependencies: internal header `../../src/tbb/intrusive_list.h` and `common/utils.h`.
- Integration role: low-level container integrity test for internal scheduler/runtime data structures that rely on intrusive lists.
- Risks: manual `new`/`delete` and iterator mutation inside erase loops make this sensitive to UB if implementation contracts change; very large element count may make failures expensive to debug.
- Study notes: two mapping styles are covered: inheritance from `intrusive_list_node` and member-pointer-based node location, which is the main internal API distinction.

## `sources/mold/third-party/tbb/test/tbb/test_join_node.cpp`
- Purpose: main runtime test driver for `join_node` queueing/reserving/tag_matching behavior, tagged-buffer internals, recirculating-tag scenarios, multiple-predecessor edge removal, and per-port reservation.
- Important symbols/configuration: depends heavily on helpers from `test_join_node.h`; `recirc_output_func_body`, `tag_recirculation_test`, `generate_recirc_test`; explicit `TEST_CASE`s for tagged buffers, main policy runs, predecessor-removal regression, and `reserve/release` on reserving ports.
- Dependencies: `test_join_node.h` and `common/test_join_node_multiple_predecessors.h`.
- Integration role: orchestrates the reusable join-node test machinery and adds top-level regression cases not embedded in the helper header.
- Risks: behavior is spread across header templates and this driver; recirculation tests rely on custom feedback loops and global counters, so failures can be nonlocal.
- Study notes: read this together with `test_join_node.h`; the visible top-level cases are mostly policy selection and targeted regressions.

## `sources/mold/third-party/tbb/test/tbb/test_join_node.h`
- Purpose: shared template-heavy test harness for `join_node`, covering queueing/reserving/tag matching, key matching, message-based key matching emulation, tagged buffer/hash-buffer internals, serial/parallel tuple generation, and recirculation helpers.
- Important symbols/configuration: large helper set including message/key wrapper types (`MyKeyFirst`, `MyMessageKeyWithoutKey`, etc.), `hash_buffer_test`, `makeJoin<N,...>`, `input_node_helper`, `serial_queue_helper`, `parallel_test`, `serial_test`, `test_input_port_policies`, and `test_main`; many globals such as `Count`, `Recirc_count`, `outputCheck`, `all_input_nodes`.
- Dependencies: public flow-graph headers plus internal types `type_to_key_function_body`, `hash_buffer`, `tbb_hash_compare`; relies on `common/checktype.h` and `common/graph_utils.h`.
- Integration role: central reusable scaffold for all join-node test translation units, including preview and key-matching variants.
- Risks: this is tightly coupled to internal TBB key-extraction/hash-buffer machinery and uses many globals/macros; compile-time and diagnostic complexity are high because policy, tuple arity, and message type are all template axes.
- Study notes: the file effectively encodes the join-node behavioral model; `test_input_port_policies` is the clearest entry point for understanding differences among reserving, queueing, and tag-matching ports.

## `sources/mold/third-party/tbb/test/tbb/test_join_node_key_matching.cpp`
- Purpose: specializes the generic join-node harness for public `key_matching` policy and adds deduction-guide and concept-constraint coverage.
- Important symbols/configuration: `test_deduction_guides`; `generate_test<serial_test/...>` and `generate_test<parallel_test/...>` instantiated with `MyKey*` message types and `key_matching<int/std::string/&>`; C++20 concepts build argument-validity matrices for constructor bodies.
- Dependencies: `test_join_node.h` and `common/concepts_common.h`.
- Integration role: ensures key-based tuple matching works across user-defined key carriers and reference-key policies, while also pinning template constraints.
- Risks: reference-key cases and custom key wrappers are intentionally tricky; the concept metaprogramming is extensive and can fail noisily under compiler/library changes.
- Study notes: compare this file with the message-key variant to see the difference between external key functors and message-provided `key()` extraction.

## `sources/mold/third-party/tbb/test/tbb/test_join_node_key_matching_n_args.cpp`
- Purpose: extends `key_matching` join-node coverage to many tuple arities using prebuilt tuple aliases `T2` through `T10`.
- Important symbols/configuration: chained `make_tuple` aliases compose heterogeneous key-carrying types; `TEST_CASE_TEMPLATE_N_ARGS` reduces workload in low-workload debug builds.
- Dependencies: `test_join_node.h` and the generic `generate_test`/`serial_test`/`parallel_test` harness.
- Integration role: catches arity-dependent bugs in variadic `join_node` key matching beyond the small fixed cases in the base key-matching test file.
- Risks: heavy template instantiation footprint; debug-build object-size concern is explicitly documented and partially mitigated by macro gating.
- Study notes: useful mostly for coverage breadth, not new semantics; all interesting behavior still lives in `test_join_node.h`.

## `sources/mold/third-party/tbb/test/tbb/test_join_node_msg_key_matching.cpp`
- Purpose: tests preview-style message-based key matching, where message objects expose keys directly rather than requiring constructor functors.
- Important symbols/configuration: enables `TBB_PREVIEW_FLOW_GRAPH_FEATURES`; defines `message_key` for deduction-guide checks; test cases instantiate `generate_test` with `message_based_key_matching<...>` and wrapper types lacking normal `my_key` support.
- Dependencies: `test_join_node.h`, especially the custom `message_based_key_matching` marker and `key_from_message` support.
- Integration role: validates the preview pathway layered on top of the same join-node harness, especially for message types whose usable key source differs from normal field-based extraction.
- Risks: preview feature status means semantics may move; test types intentionally include “broken” traditional key layouts, so failures may be subtle if fallback resolution changes.
- Study notes: this file is the clearest consumer of the `message_based_key_matching` shim declared in the shared header.

## `sources/mold/third-party/tbb/test/tbb/test_join_node_msg_key_matching_n_args.cpp`
- Purpose: scales message-based key matching tests across many tuple arities.
- Important symbols/configuration: preview feature enabled; tuple aliases `T1`..`T10` composed from `MyMessageKey*` wrappers; workload macro trims cases in low-workload debug builds.
- Dependencies: `test_join_node.h` and its message-key-matching support.
- Integration role: breadth test for variadic preview key matching, analogous to the non-preview n-args file.
- Risks: same compile-time/object-size pressure as other n-arg join tests, plus preview-feature churn.
- Study notes: semantically redundant with the smaller message-key file, but important for arity stress.

## `sources/mold/third-party/tbb/test/tbb/test_join_node_preview.cpp`
- Purpose: preview-feature testbed for join-node follows/precedes constructors and `try_put_and_wait` behavior across queueing, reserving, standard key matching, and message-based key matching.
- Important symbols/configuration: enables `TBB_PREVIEW_FLOW_GRAPH_FEATURES`; `jn_follows_and_precedes`, `jn_msg_key_matching_follows_and_precedes`, `test_try_put_and_wait_queueing`, `test_try_put_and_wait_reserving`, `test_try_put_and_wait_key_matching`; `int_wrapper` models both explicit-functor and message-key cases.
- Dependencies: `test_join_node.h`, `common/test_join_node_multiple_predecessors.h`, and `common/test_follows_and_precedes_api.h`.
- Integration role: consolidates preview-only API coverage that does not belong in the stable join-node test files.
- Risks: ordering assertions in `try_put_and_wait` are deliberately specific to single-thread (`task_arena(1)`) execution and queue/pull semantics; preview APIs are more likely to shift upstream.
- Study notes: the `try_put_and_wait` cases are useful for understanding how join-node backpressure composes with serial rejecting successors and different input-port storage models.
