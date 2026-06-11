## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_types_impl.h`
- Purpose: internal flow-graph type support for key-matching joins, tuple metaprogramming, aligned storage, and `tagged_msg` variant-like payloads. It is explicitly gated behind `__TBB_flow_graph_H`.
- Important symbols: `KeyTrait`, `wrap_tuple_elements`, `wrap_key_tuple_elements`, `make_sequence`, `aligned_pair`/`aligned_triple`, `WrapperBase`/`Wrapper<T>`, `tagged_msg<TagType,...>`, helpers `cast_to`, `is_a`, and `op_stat`.
- Dependencies/integration: assumes surrounding flow-graph machinery provides `type_to_key_function_body`, `aligned_space`, `throw_exception`, `exception_id::bad_tagged_msg_cast`, and `punned_cast`. `tagged_msg` is the visible integration point for typed flow-graph messages.
- ABI/implementation notes: manual storage uses `char[]`, placement `new`, explicit destruction, `alignas`, virtual dispatch, and `dynamic_cast`. `tagged_msg` is not a `std::variant`; its behavior depends on RTTI and wrapper layout.
- Risks: heavy manual lifetime management, array-specialized wrapper complexity, and `dynamic_cast` cost. Misuse of unlisted message types intentionally fails via incomplete `ERROR_Type_Not_allowed...`. Exception-safety is handled with unwind guards, but this area is fragile and worth tracing carefully.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_hash_compare.h`
- Purpose: hash/equality adapter layer used by TBB hash-based containers, plus optional fallback `std::hash` specializations.
- Important symbols: `d1::hash_compare<Key, Hash, KeyEqual>`, `d1::tbb_hash_compare<Key>`, and the C++20 `d0::hash_compare` concept.
- Dependencies/integration: depends on `_containers_helpers.h` for `has_transparent_key_equal`; integrates with concurrent hash containers by normalizing hash/equality APIs and enabling transparent lookup when supported.
- Configuration: `__TBB_CPP20_CONCEPTS_PRESENT` adds the concept; `TBB_DEFINE_STD_HASH_SPECIALIZATIONS` controls `std::hash<std::pair<...>>` and, on some standard libraries, `std::hash<std::basic_string<...>>`.
- Risks/study notes: the adapter exposes both unary hash and binary equality through `operator()`, so overload resolution matters. The optional `std` specializations can affect ODR/portability expectations across toolchains.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_intrusive_list_node.h`
- Purpose: minimal node base for intrusive linked lists used elsewhere in TBB internals.
- Important symbols: `d1::intrusive_list_node` with `my_prev_node` and `my_next_node`.
- Dependencies/integration: intended to be inherited by types consumed by `member_intrusive_list<T>`; this header only provides the node hooks.
- Configuration: under `TBB_USE_ASSERT`, default construction self-links the node, helping detect misuse in debug builds.
- Risks/study notes: intrusive structures push ownership/lifetime correctness to the embedding type. Release builds lose the self-linking guard behavior.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_machine.h`
- Purpose: low-level platform abstraction for yielding, fences, pause instructions, bit operations, and floating-point control environment capture/restore.
- Important symbols: `yield`, `atomic_fence_seq_cst`, `machine_pause`, `machine_log2`, `machine_reverse_bits`, `cpu_ctl_env`, and the `gnu_builtins`/`msvc_intrinsics` helpers.
- Dependencies/integration: feeds `_utils.h` primitives like `log2`, backoff, and bit reversal. It also bridges platform FPU state management into scheduler/runtime code.
- Configuration: many architecture/compiler branches (`_WIN32`, x86/x64, ARM, GCC/Clang/MSVC, `__TBB_CPU_CTL_ENV_PRESENT`, `TBB_USE_CLANG_BITREVERSE_BUILTINS`). Some paths use inline asm or compiler intrinsics.
- ABI/implementation notes: `cpu_ctl_env` shape differs by platform; fallback implementation heap-allocates `fenv_t` via exported runtime allocators.
- Risks: correctness depends on exact target/compiler macros. The low-level asm/intrinsic branches are ABI-sensitive and hard to test exhaustively; the fallback `fenv` path adds allocation and copy semantics that differ materially from register-based implementations.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_mutex_common.h`
- Purpose: C++20 concepts describing the scoped-lock API shape expected from TBB mutex types.
- Important symbols: `mutex_scoped_lock`, `rw_mutex_scoped_lock`, `scoped_lockable`, `rw_scoped_lockable`.
- Dependencies/integration: depends on `_utils.h` concept helpers like `adaptive_same_as`; used as compile-time constraints for mutex-aware templates when concepts are enabled.
- Configuration: fully inactive unless `__TBB_CPP20_CONCEPTS_PRESENT` is set.
- Risks/study notes: this is interface validation only, not implementation. In non-strict mode `adaptive_same_as` allows convertibility instead of exact type equality, so constraints are intentionally loose.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_namespace_injection.h`
- Purpose: establishes `oneapi::tbb` as an alias to the `::tbb` namespace.
- Important symbols: empty `namespace tbb {}` declaration and `namespace oneapi { namespace tbb = ::tbb; }`.
- Dependencies/integration: a namespace-compatibility shim for OneAPI-branded public APIs.
- ABI/study notes: no code generation; purely namespace surface management.
- Risks: minimal, but include order matters if consumers assume `tbb` is already declared elsewhere.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_node_handle.h`
- Purpose: internal node-handle support for map/set extract/merge-style APIs.
- Important symbols: `node_handle_accessor`, `node_handle_base<Value, Node, Allocator>`, `node_handle<Key, Value, Node, Allocator>`, and the set specialization `node_handle<Key, Key, Node, Allocator>`.
- Dependencies/integration: depends on allocator traits helpers and on `Node` exposing `storage()` and `value()`. `node_handle_accessor` bypasses namespace-versioning friction by centralizing privileged access.
- ABI/implementation notes: ownership is RAII-based; destruction explicitly destroys stored value then deallocates rebound `node`. Move assignment destroys current node before stealing.
- Risks: allocator correctness is critical. `key()`/`value()`/`mapped()` use `const_cast` to provide mutable references from logically-owned handles, matching standard node-handle semantics but making empty-handle assertions important.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_pipeline_filters.h`
- Purpose: core internal machinery for `parallel_pipeline` filters, token transport, parse-tree filter composition, and runtime-owned filter creation.
- Important symbols: `base_filter`, `flow_control`, `token_helper`, `use_allocator`, `concrete_filter` specializations for input/intermediate/output stages, `filter_node`, `filter_node_ptr`, `filter_node_leaf`, `filter_input`, `filter_output`.
- Dependencies/integration: ties together `_task.h`, `_pipeline_filters_deduction.h`, `_utils.h::invoke`, `tbb_allocator`-style runtime allocation, and exported runtime types/functions in `r1` like `pipeline`, `stage_task`, `allocate_memory`, `deallocate_memory`, `set_end_of_input`.
- Configuration: filter mode bits encode serial/order/nullability; fallback trivial-copyability emulation exists for older compilers.
- ABI/implementation notes: tokens may be passed either as raw `void*` reinterpretations for small trivially copyable types or heap-allocated objects for larger/non-trivial ones. `filter_node` uses intrusive atomic refcounting and explicit runtime deallocation.
- Risks: the `void*` token encoding is subtle and depends on object size/trivial copyability assumptions. Ownership of heap-backed tokens and cancellation cleanup flows through `finalize`, so leaks or double-destroys would arise if stage integration is wrong.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_pipeline_filters_deduction.h`
- Purpose: deduces filter input/output types from callable `operator()` signatures.
- Important symbols: `declare_filter_types`, `filter_body_types`, specializations for const and non-const member call operators.
- Dependencies/integration: consumed by `_pipeline_filters.h` aliases `filter_input` and `filter_output`.
- Constraints: only handles callables whose `operator()` has one argument and a non-overloaded addressable signature matching the specialization set.
- Risks/study notes: generic lambdas, overloaded call operators, or more complex callable forms are outside what is visible here and may require other deduction paths elsewhere.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_range_common.h`
- Purpose: shared range/splitting utilities and C++20 range/iterator concepts for TBB algorithms.
- Important symbols: `split`, `proportional_split`, `range_split_object_provider`, `get_range_split_object`, `range_iterator_type`, and concepts `blocked_range_value`, `splittable`, `tbb_range`, `container_based_sequence`.
- Dependencies/integration: relies on `_utils.h` concept helpers; intended for partitioners and algorithm templates that need uniform split semantics.
- Configuration: concept-heavy API only activates under `__TBB_CPP20_CONCEPTS_PRESENT`.
- Risks/study notes: `range_split_object_provider` chooses `proportional_split` only if the `Range` constructor exists; otherwise it silently degrades to `split`, so proportional partitioning support is opt-in by type shape.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_rtm_mutex.h`
- Purpose: declaration-side wrapper for a speculative RTM-backed spin mutex.
- Important symbols: `rtm_mutex`, nested `scoped_lock`, internal state enum `rtm_state`, exported runtime hooks `r1::acquire`, `r1::try_acquire`, `r1::release`, and `set_name`.
- Dependencies/integration: privately inherits `spin_mutex`, uses profiling hooks, and delegates actual lock mechanics to runtime `r1` functions.
- ABI/implementation notes: `alignas(max_nfs_size)` makes the mutex cache-line-sized/aligned. `scoped_lock` records both owning mutex pointer and transaction-vs-real-lock state.
- Risks: behavior is mostly opaque from this header because critical logic is in exported runtime functions. RTM/speculation paths are architecture-sensitive; fallback/abort behavior must be studied in the implementation source, not inferred here.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_rtm_rw_mutex.h`
- Purpose: reader-writer analogue of `rtm_mutex`, supporting speculative reader/writer transactions plus upgrade/downgrade.
- Important symbols: `rtm_rw_mutex`, nested `scoped_lock`, `rtm_type`, `write_flag`, exported hooks `acquire_writer`, `acquire_reader`, `upgrade`, `downgrade`, `try_acquire_*`, `release`, and `set_name`.
- Dependencies/integration: privately inherits `spin_rw_mutex`; uses profiling and runtime `r1` implementations for all substantive locking operations.
- ABI/implementation notes: `write_flag` is separately aligned to `speculation_granularity` 64, suggesting contention coordination for speculation-aware writes.
- Risks: upgrade/downgrade semantics depend entirely on runtime implementation. The lock is explicitly unfair and spinning, so starvation/fallback behavior needs investigation outside this header.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_scoped_lock.h`
- Purpose: generic RAII lock wrappers for mutexes exposing standard `lock`/`try_lock` or shared-lock APIs.
- Important symbols: `unique_scoped_lock<Mutex>` and `rw_scoped_lock<Mutex>`.
- Dependencies/integration: relies on `__TBB_ASSERT`; otherwise only assumes mutex member functions like `lock`, `unlock`, `lock_shared`, `upgrade`, `downgrade`.
- Implementation notes: these wrappers assume mutex operations do not throw. `rw_scoped_lock` tracks writer/reader mode via `m_is_writer`.
- Risks/study notes: unlike standard library lock wrappers, there is no adopt/defer state. Upgrade path sets `m_is_writer = true` before calling `upgrade()`, so correctness assumes `upgrade()` preserves consistent state even if it internally releases/reacquires.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_segment_table.h`
- Purpose: generic segmented-storage backbone for TBB containers, with embedded-table fast path, dynamic table extension, segment allocation coordination, and allocator-aware copy/move/swap.
- Important symbols: `segment_table<T, Allocator, DerivedType, PointersPerEmbeddedTable>`, `segment_index_of`, `segment_base`, `segment_size`, `internal_subscript`, `enable_segment`, `extend_table_if_necessary`, `clear`, `reserve`.
- Dependencies/integration: depends on allocator helpers, `_template_helpers.h::try_call/disjunction`, `_utils.h::atomic_backoff/log2`, `_exception.h`, and CRTP hooks in `DerivedType` such as `create_segment`, `destroy_segment`, `copy_segment`, `move_segment`, `allocate_long_table`, `nullify_segment`, `destroy_elements`.
- ABI/implementation notes: segment pointers stored in the table are offset-adjusted (`new_segment - segment_base`) so element indexing can use `segment[index]`. There is a special failure sentinel `reinterpret_cast<segment_type>(1)`.
- Concurrency/configuration: uses atomics for active table pointer, per-segment pointers, size, first-block metadata, and allocation-failure flag. Embedded vs long-table capacity is compile-time controlled by `PointersPerEmbeddedTable`.
- Risks: this is one of the more intricate headers. Pointer-offset encoding, failure-tag sentinels, concurrent table extension, and allocator propagation rules are all easy places for subtle bugs. The code assumes derived hooks obey very specific invariants.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_small_object_pool.h`
- Purpose: front-end allocator wrapper for runtime small-object pools.
- Important symbols: marker base `small_object_pool`, runtime API `r1::allocate/deallocate`, and `small_object_allocator`.
- Dependencies/integration: used by task-related types and likely other scheduler internals that want pool-backed placement `new` plus ITT notifications.
- Implementation notes: `small_object_allocator::new_object` forwards constructor args after runtime allocation; `delete_object` copies the allocator first so destroying an object that embeds the allocator does not invalidate the deallocation path.
- Risks/study notes: pool ownership/lifetime lives outside this header. `m_pool` starts null and is lazily filled by runtime allocation calls, so deallocation assumes the object came from the same allocator instance lineage.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_string_resource.h`
- Purpose: macro-driven registry of instrumentation/resource string identifiers.
- Important symbols: repeated `TBB_STRING_RESOURCE(NAME, "value")` entries for algorithms, flow-graph node kinds, ports, and optional `CODE_ADDRESS`.
- Dependencies/integration: meant to be included with `TBB_STRING_RESOURCE` defined by the includer; likely feeds profiling or tracing resource tables.
- Configuration: `__TBB_FLOW_TRACE_CODEPTR` gates the `CODE_ADDRESS` resource.
- Risks/study notes: no include guards by design in the visible snippet, so it behaves like an X-macro list rather than a standalone header.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_task.h`
- Purpose: core task-runtime interface definitions for spawn/wait/suspend plumbing, wait-context trees, execution metadata, and the base `task` ABI.
- Important symbols: `slot_id`, `wait_context`, `wait_tree_vertex_interface`, `wait_context_vertex`, `reference_vertex`, `execution_data`, `spawn`, `execute_and_wait`, `wait`, `task_traits`, and `task`.
- Dependencies/integration: binds public-facing task abstractions to exported runtime entry points in `r1`; also depends on profiling hooks and `_small_object_pool.h`.
- ABI/implementation notes: `task` is `alignas(64)` with a fixed-size reserved payload and a `static_assert(sizeof(task) == task_alignment)`, so layout stability matters. `wait_context` uses a 64-bit refcount with high bits reserved for overflow detection/traits.
- Configuration: resumable-task helpers appear only under `__TBB_RESUMABLE_TASKS`, but stub runtime declarations are always present.
- Risks: this is central ABI surface. The visible header mixes ownership, waiting, cancellation contracts, and runtime callbacks. Any layout or semantic drift here would have broad impact across the vendored TBB runtime.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_task_handle.h`
- Purpose: move-only wrapper for transferring ownership of deferred task objects.
- Important symbols: `d2::task_handle_task`, `d2::task_handle`, `task_handle_accessor`, and the custom `unique_ptr` deleter.
- Dependencies/integration: built on `_task.h`, `_small_object_pool.h`, and `wait_tree_vertex_interface`. It is clearly designed to hand tasks across higher-level APIs while keeping runtime task ownership explicit.
- Implementation notes: `task_handle_task` reserves a wait-tree reference on construction and releases it in the destructor. `finalize()` routes destruction through `small_object_allocator`, optionally with `execution_data`.
- Risks/study notes: handle emptiness is explicit and comparable to `nullptr`. Accessor functions are the privileged bridge into internal code; misuse of `release()` would bypass automatic cleanup.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_template_helpers.h`
- Purpose: large grab-bag of template metaprogramming, portability shims, trait detection, pack storage, RAII helpers, and callable/introspection utilities used across TBB internals.
- Important symbols: `void_t`, `supports`, `select_size_t_constant`, `punned_cast`, `padded`, `index_sequence` fallback, `conjunction`/`disjunction` fallbacks, allocator-detection traits, `pack_element`, `raii_guard`, `try_call`, `stored_pack`, `dependent_bool`, `argument_type_of`, `type_identity`.
- Dependencies/integration: heavily reused by other headers in this work item, especially `_segment_table.h`, `_utils.h`, `_pipeline_filters.h`, and `enumerable_thread_specific.h`.
- ABI/implementation notes: mostly compile-time only, but `punned_cast` deliberately bypasses aliasing rules and `stored_pack` materially affects object layout/argument lifetime by decaying and storing copies.
- Risks: broad utility headers like this become hidden coupling points. `punned_cast`, custom logical traits, and hand-rolled callable detection are especially important to audit when modernizing compiler support.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_utils.h`
- Purpose: runtime utility layer for backoff/spin waiting, pointer/debug helpers, one-time initialization, concept helpers, and an `invoke` shim.
- Important symbols: `max_nfs_size`, `atomic_backoff`, `spin_wait_*`, `timed_spin_wait_until`, `clamp`, `log2`, `reverse_bits`, `is_power_of_two`, poisoning/assert helpers, `do_once_state`, `atomic_do_once`, concept helpers like `relaxed_convertible_to`/`adaptive_same_as`, and `delegate_base`/`delegated_function`.
- Dependencies/integration: depends on `_machine.h` for low-level operations and is a foundational dependency for many other files here.
- Configuration: several debug-only behaviors hide behind `TBB_USE_ASSERT`; concept/comparison helpers depend on C++20 feature macros.
- Risks/study notes: `atomic_do_once` is subtle and central for lazy initialization correctness. Debug poisoning helpers disappear in release builds, so they aid diagnosis but do not enforce safety.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_waitable_atomic.h`
- Purpose: minimal wait/notify wrapper around `std::atomic` backed by address-based runtime waiters.
- Important symbols: runtime hooks `r1::wait_on_address`/`notify_by_address*`, `adaptive_wait_on_address`, and `waitable_atomic<T>`.
- Dependencies/integration: uses `_utils.h` timed spinning and delegated predicates, then falls back to runtime parking on address.
- Implementation notes: exposed API is intentionally narrow: `load`, `exchange`, `wait`, `notify_one_relaxed`. Waiting uses spin-then-block and rechecks the predicate after wakeup.
- Risks: no `store` or `notify_all` wrapper is exposed here, so callers must coordinate external writes carefully. Waiting is keyed on `this`, not `my_atomic`, which is fine only because the wrapper object is the wait-address identity.

## `sources/mold/third-party/tbb/include/oneapi/tbb/enumerable_thread_specific.h`
- Purpose: public `enumerable_thread_specific` container implementation, backed by lazily-created per-thread/per-suspend-point locals plus enumeration and combination utilities.
- Important symbols: `ets_key_usage_type`, `ets_base`, `ets_key_selector`, `enumerable_thread_specific`, iterators `enumerable_thread_specific_iterator` and `segmented_iterator`, constructors `construct_by_*`, callback polymorphism `callback_base`/`callback_leaf`, `ets_element`, and `flattened2d`.
- Dependencies/integration: builds on detail helpers, `concurrent_vector`, allocators, profiling, OS TLS APIs, and `task.h` for suspend-aware keys. It is a public wrapper exported into `tbb::v1`.
- Configuration: three keying modes are visible: `ets_no_key`, `ets_key_per_instance`, and optionally `ets_suspend_aware`. Windows vs pthread TLS backends are selected per platform.
- ABI/implementation notes: locals live inside a `concurrent_vector<padded<ets_element<T>>>`, so addresses stay stable. Hash-table metadata in `ets_base` tracks key-to-local mappings; `ets_key_per_instance` adds native TLS caching.
- Risks: concurrency and lifetime are nontrivial. `table_lookup` grows lock-free-ish hash arrays with open addressing and root-table replacement. Move operations sometimes implement semantics via swap or elementwise move rather than pure pointer stealing, so studying exception and iterator/address guarantees is important.
