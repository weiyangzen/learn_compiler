## `sources/mold/third-party/tbb/include/oneapi/tbb/flow_graph.h`

Purpose: primary public header for oneTBB flow-graph programming. It exposes the graph object model, node APIs, edge helpers, naming/profiling hooks, and most inline behavior for message-passing task graphs.

Important symbols/configuration:
- Core types: `graph`, `graph_node`, `sender<T>`, `receiver<T>`, `continue_msg`, `null_type`, `concurrency { unlimited, serial }`.
- C++20 concepts gate body signatures when `__TBB_CPP20_CONCEPTS_PRESENT` is enabled: `function_node_body`, `continue_node_body`, `input_node_body`, `multifunction_node_body`, `async_node_body`, `sequencer`, `join_node_functions`.
- Feature/test macros materially alter ABI/behavior surfaces: `__TBB_PREVIEW_FLOW_GRAPH_TRY_PUT_AND_WAIT`, `__TBB_PREVIEW_FLOW_GRAPH_NODE_SET`, `__TBB_PREVIEW_MESSAGE_BASED_KEY_MATCHING`, `TBB_USE_PROFILING_TOOLS`.
- `message_metainfo` exists only under `TRY_PUT_AND_WAIT`; it carries waiter references through graph edges so blocking `try_put_and_wait` can reserve/release completion state.
- `combine_tasks`/`order_tasks` merge spawned `graph_task*` results while respecting priority ordering.

Key node implementations visible here:
- Source/executable: `input_node`, `function_node`, `multifunction_node`, `continue_node`, `async_node`.
- Routing/buffering: `broadcast_node`, `buffer_node`, `queue_node`, `sequencer_node`, `priority_queue_node`, `overwrite_node`, `write_once_node`, `limiter_node`, `split_node`.
- Join/index/composition: `join_node` specializations (`reserving`, `queueing`, `key_matching`), `indexer_node` arity specializations, `composite_node`.
- Edge utilities: overloaded `make_edge`/`remove_edge`, `copy_body`, `set_name`.

Dependencies/integration:
- Pulls in many internal detail headers: `_flow_graph_impl.h`, `_flow_graph_*_impl.h`, `_task.h`, `_aggregator.h`, `_small_object_pool.h`, `_pipeline_filters.h`, profiling, arena/task context support.
- Depends heavily on internal caches (`broadcast_cache`, `round_robin_cache`, predecessor caches) and `graph_task` task scheduling via `spawn_in_graph_arena` / `enqueue_in_graph_arena`.
- `async_node` bridges to `receiver_gateway` from `flow_graph_abstractions.h`.
- Public API is re-exported into `tbb::flow::v1`.

Concurrency/state risks visible in code:
- Several nodes use internal reservation protocols (`try_reserve` / `try_consume` / `try_release`); misuse or edge mutation while active can produce unexpected behavior. `continue_receiver::remove_predecessor` explicitly warns active-graph removal can break trigger counts.
- `buffer_node` family serializes state through an aggregator and a `forwarder_busy` flag; correctness depends on the op queue and deferred forwarding task.
- `overwrite_node::register_successor` contains a special task to break a push/pull registration loop, indicating a subtle race around successor registration and reservation.
- `limiter_node` tracks `my_count`, `my_tries`, `my_future_decrement`; correctness is sensitive to interleaving of decrements and failed forwards.
- `try_put_and_wait` mode adds waiter lifetime bookkeeping; leaks/releases would be correctness-critical.
- Many nodes reset edges only under `rf_clear_edges`; bodies only reset under `rf_reset_bodies`.

Study notes:
- The file is a thin public layer around substantial hidden machinery in included `detail/_flow_graph_*` headers; this header is still important because many semantics are inline here.
- Node API pattern is consistent: `try_put_task` returns `nullptr` for reject, `SUCCESSFULLY_ENQUEUED` for accepted/no new task, or a concrete `graph_task*` to schedule.
- The public namespace is almost entirely aliases from `detail::d2`; source readers should track `d1` vs `d2` carefully because both appear in this file.

## `sources/mold/third-party/tbb/include/oneapi/tbb/flow_graph_abstractions.h`

Purpose: minimal abstraction layer for external asynchronous producers feeding a flow graph.

Important symbols/configuration:
- `graph_proxy`: abstract interface with `reserve_wait()` and `release_wait()` so external work can extend graph lifetime.
- `receiver_gateway<Input>`: extends `graph_proxy` with `try_put(const input_type&)` for submitting external results/signals.

Dependencies/integration:
- Used by `async_node` in `flow_graph.h`; the node’s gateway implementation calls graph wait reservation/release and forwards produced output.
- No build-time feature macros here beyond the include guard.

Risks:
- Lifetime correctness is delegated entirely to implementations. A user/implementation that calls `reserve_wait()` without a matching `release_wait()` can keep the graph from completing.
- Interface is pure virtual and intentionally tiny; no thread-safety guarantees are expressed in this header.

Study notes:
- This header is API surface only; behavior lives in concrete implementations like `async_node::receiver_gateway_impl`.
- Useful to read alongside `async_node` rather than in isolation.

## `sources/mold/third-party/tbb/include/oneapi/tbb/global_control.h`

Purpose: public controls for process-wide scheduler settings and task-scheduler attachment/finalization.

Important symbols/configuration:
- `global_control::parameter` enum: `max_allowed_parallelism`, `thread_stack_size`, `terminate_on_exception`, internal `scheduler_handle`.
- `global_control(parameter, size_t)` creates an active control object; destructor destroys it via exported runtime calls.
- `active_value(parameter)` queries effective runtime value.
- `task_scheduler_handle`: RAII wrapper for attached scheduler lifetime, move-only, default-empty, attachable via `task_scheduler_handle(attach)`.
- Finalization constants: `release_nothrowing`, `finalize_nothrowing`, `finalize_throwing`.
- Free functions `finalize(task_scheduler_handle&)` and `finalize(..., std::nothrow_t)` expose blocking worker termination.

Dependencies/integration:
- Runtime entry points live in `detail::r1`: `create`, `destroy`, `global_control_active_value`, `get`, `finalize`.
- Uses `_attach.h`, `_exception.h`, `_template_helpers.h` for attach tag and exception wrapper support.
- Re-exports `global_control`, `attach`, `finalize`, `task_scheduler_handle`, and `unsafe_wait` into `tbb::v1`.

Risks:
- Parameter semantics are runtime-defined; this header only validates obvious bad values (`max_allowed_parallelism != 0`, Windows-specific stack-size constraints).
- `task_scheduler_handle::release()` finalizes with nonthrowing release semantics and nulls the handle; callers relying on blocking termination must use `finalize`.
- `unsafe_wait` is surfaced from `r1`, hinting that some low-level waiting API is intentionally exposed but not defined here.

Study notes:
- This is an ABI-sensitive wrapper header: `global_control` keeps `my_reserved` specifically for backward compatibility.
- Behavior is largely in exported runtime functions, so source study here is about API/lifetime rules rather than scheduling internals.

## `sources/mold/third-party/tbb/include/oneapi/tbb/info.h`

Purpose: public topology/introspection utilities for NUMA/core-type aware scheduling, compiled only when arena binding support is enabled.

Important symbols/configuration:
- Entire header is gated by `__TBB_ARENA_BINDING`.
- Public IDs: `numa_node_id`, `core_type_id`.
- `constraints` struct stores optional scheduling hints: `numa_id`, `max_concurrency`, `core_type`, `max_threads_per_core`, with fluent setters.
- Runtime-exported queries in `r1`: `numa_node_count`, `fill_numa_indices`, `numa_default_concurrency`, `core_type_count`, `fill_core_type_indices`, `constraints_default_concurrency`, `constraints_threads_per_core`.
- Convenience wrappers: `numa_nodes()`, `core_types()`, `default_concurrency(numa_node_id)`, `default_concurrency(constraints)`.

Dependencies/integration:
- Uses `std::vector` to materialize runtime topology info.
- Designed to feed scheduler/task_arena constraints, though the actual consumers are outside this snippet.

Risks:
- API availability depends entirely on `__TBB_ARENA_BINDING`; code using it must tolerate absence.
- `constraints` fields default to `-1` sentinel values; there is no validation in setters.
- Reserved parameters in `r1` calls indicate ABI growth points.

Study notes:
- This is a thin inline veneer over runtime topology discovery.
- `default_concurrency(constraints)` short-circuits to `c.max_concurrency` when positive, avoiding runtime lookup.

## `sources/mold/third-party/tbb/include/oneapi/tbb/memory_pool.h`

Purpose: preview memory-pool API built on top of oneTBB scalable allocator/RML memory pool primitives.

Important symbols/configuration:
- Entire header requires `TBB_PREVIEW_MEMORY_POOL`; otherwise preprocessing fails.
- `pool_base`: noncopyable base exposing `recycle()`, `malloc()`, `free()`, `realloc()`, and protected `destroy()`.
- `memory_pool_allocator<T, P>`: STL-style allocator adapter bound to a `pool_base`-like object.
- `memory_pool<Alloc>`: thread-safe variable-size pool using an underlying allocator `Alloc`.
- `fixed_pool`: pool backed by a single user-supplied buffer.

Dependencies/integration:
- Depends on `scalable_allocator.h` and `rml::pool_*` APIs (`pool_create_v1`, `pool_malloc`, `pool_realloc`, `pool_destroy`, etc.).
- Exception paths use `throw_exception` with `std::bad_alloc`, `std::runtime_error`, `std::invalid_argument`.
- `memory_pool_allocator` is compatible with standard allocator-based containers.

Risks:
- Preview-only API suggests instability.
- `fixed_pool` is one-shot: `allocate_request` zeroes `my_size` after first use and asserts the buffer is not reused.
- `memory_pool` callback bridge assumes allocator units are `sizeof(Alloc::value_type)` and that raw byte counts remain aligned to that unit.
- Exception-disabled behavior is only partially addressed; comments acknowledge limited support.

Study notes:
- This header is mostly self-contained and useful for understanding allocator integration boundaries.
- `memory_pool_allocator<void, P>` exists for allocator completeness and rebind support.
- Destruction order matters: `memory_pool::~memory_pool()` destroys the pool before `my_alloc` is torn down.

## `sources/mold/third-party/tbb/include/oneapi/tbb/mutex.h`

Purpose: simple non-recursive, non-fair mutex implementation using a waitable atomic flag.

Important symbols/configuration:
- Public type `tbb::mutex` with `scoped_lock = unique_scoped_lock<mutex>`.
- Traits: `is_rw_mutex = false`, `is_recursive_mutex = false`, `is_fair_mutex = false`.
- Locking primitives: `lock()`, `try_lock()`, `unlock()`.

Dependencies/integration:
- Uses `detail/_waitable_atomic.h` for `waitable_atomic<bool>`.
- Uses `profiling.h` and `_mutex_common.h` for ITT instrumentation (`create_itt_sync`, `call_itt_notify`).

Risks:
- Implementation is minimal spin-then-wait on a single boolean; fairness is explicitly false.
- `unlock()` uses `exchange(false)` then `notify_one_relaxed()`, relying on comments about barrier requirements and the atomic implementation for correctness.
- No shared/read mode.

Study notes:
- Good example of new-style oneTBB synchronization primitives delegating parking to `waitable_atomic` instead of a heavier OS mutex.
- `try_lock()` uses a fast relaxed load before `exchange(true)` to avoid unnecessary writes.

## `sources/mold/third-party/tbb/include/oneapi/tbb/null_mutex.h`

Purpose: no-op mutex type for template substitution where locking overhead should be compiled out.

Important symbols/configuration:
- `null_mutex` with nested `scoped_lock`.
- All operations are trivial success/no-op.
- Traits: `is_rw_mutex = false`, `is_recursive_mutex = true`, `is_fair_mutex = true`.

Dependencies/integration:
- Included by generic components that are templated on mutex type; for example some flow-graph caches can be instantiated with null locking.

Risks:
- Provides no synchronization at all; using it in truly concurrent code is only safe when higher-level invariants eliminate races.
- Trait values advertise permissive capabilities even though there is no real enforcement.

Study notes:
- Its purpose is policy substitution, not a debugging stub.
- The nested `scoped_lock` matches the interface shape expected by generic lock wrappers.

## `sources/mold/third-party/tbb/include/oneapi/tbb/null_rw_mutex.h`

Purpose: no-op read/write mutex type for generic code paths that want an RW-mutex interface without synchronization cost.

Important symbols/configuration:
- `null_rw_mutex` with nested `scoped_lock`.
- Supports writer/reader-style methods: `lock`, `lock_shared`, `try_lock_shared`, `upgrade_to_writer`, `downgrade_to_reader`, all succeeding trivially.
- Traits: `is_rw_mutex = true`, `is_recursive_mutex = true`, `is_fair_mutex = true`.

Dependencies/integration:
- Used as a policy type in templates such as flow-graph caches/buffers when locking can be omitted.

Risks:
- Same as `null_mutex`: zero protection. Shared/exclusive distinctions are semantic no-ops.
- `scoped_lock::is_writer()` always returns true, so code must not depend on a meaningful mode query under this type.

Study notes:
- Important for understanding why some containers in `flow_graph.h` can be instantiated with either `spin_rw_mutex` or `null_rw_mutex`.

## `sources/mold/third-party/tbb/include/oneapi/tbb/parallel_for.h`

Purpose: public parallel loop algorithm for range-based and index-based iteration, with partitioner and task-group-context support.

Important symbols/configuration:
- C++20 concepts: `parallel_for_body`, `parallel_for_index`, `parallel_for_function`.
- Core task type: `start_for<Range, Body, Partitioner>`, a `task` that owns range, body, partition state, parent node, and small-object allocator.
- Public overloads support:
  - generic `Range` + `Body`
  - integer-style `first, last[, step], function`
  - partitioners: default, `simple_partitioner`, `auto_partitioner`, `static_partitioner`, `affinity_partitioner`
  - optional `task_group_context&`
- `parallel_for_body_wrapper` converts stepped integer loops into a `blocked_range<Index>` body.

Dependencies/integration:
- Relies on `partitioner.h`, `blocked_range.h`, `task_group.h`, `_task.h`, `_small_object_pool.h`.
- Scheduling and wait behavior go through low-level task APIs such as `execute_and_wait`, `spawn_task`, `fold_tree`, `wait_node`, `tree_node`.

Risks:
- Integer overloads reject `step <= 0` via `throw_exception(exception_id::nonpositive_step)`.
- Correctness/performance depend on `Range` and `Partitioner` satisfying implicit contracts from internal partitioner code.
- `parallel_for_index` concept requires arithmetic properties that custom index types must satisfy precisely.

Study notes:
- The algorithm is task-tree based: splitting allocates right siblings and continuation parents explicitly.
- `start_for::run` creates a fresh `task_group_context(PARALLEL_FOR)` unless the caller supplies one.
- Range-based and integer-based overloads converge through the same task engine.

## `sources/mold/third-party/tbb/include/oneapi/tbb/parallel_for_each.h`

Purpose: parallel for-each over iterators/ranges, optionally with dynamic work generation via a `feeder`.

Important symbols/configuration:
- Public `feeder<Item>` abstract interface lets the body `add()` more work items during execution.
- C++20 concept `parallel_for_each_body` accepts bodies invocable either as `body(item)` or `body(item, feeder)`.
- Internal dispatch:
  - `parallel_for_each_operator_selector` chooses body form.
  - `feeder_impl` spawns newly added work as `feeder_item_task`.
  - `for_each_root_task` has iterator-category specializations for input, forward, and random-access iterators.
- `parallel_for_each` overloads support iterator pairs, mutable ranges, const ranges, and optional `task_group_context`.

Dependencies/integration:
- Reuses `parallel_for` for random-access iterators.
- Uses task primitives, aligned storage, small-object allocation, and wait contexts for dynamic work accounting.
- Iterator-category dispatch uses either concepts or classic tag inheritance depending on C++20 availability.

Risks:
- Dynamic work generation means completion depends on correct wait-context reservation/release; the implementation explicitly reserves/releases around spawned feeder tasks.
- Input-iterator handling copies/moves items into an internal block buffer; body semantics differ from forward/random-access cases because original iterators cannot be revisited safely.
- Body signature deduction around feeder support is template-heavy and could be brittle for unusual call operators or generic lambdas.

Study notes:
- The root algorithm is chunked in blocks of 4 for input/forward iterators, but random-access dispatch bypasses that and delegates to `parallel_for`.
- `get_item_type` tries to infer feeder item type from the body’s `operator()`; otherwise it falls back to the iterator value type.
- This header mixes API and substantial scheduling machinery; it is not just overload forwarding.

## `sources/mold/third-party/tbb/include/oneapi/tbb/parallel_invoke.h`

Purpose: run multiple callables in parallel, optionally under a caller-supplied `task_group_context`.

Important symbols/configuration:
- `function_invoker<Function, WaitObject>`: task wrapper that executes one callable and releases a wait object.
- `invoke_subroot_task<F1,F2,F3>`: helper task for batching three functions under one subroot with reference-counted completion.
- `invoke_recursive_separation(...)`: recursive variadic decomposition into spawned tasks and/or subroots.
- Public API: `parallel_invoke(Fs&&... fs)` with at least two callables; last argument may instead be a `task_group_context`.

Dependencies/integration:
- Uses low-level task APIs, `wait_context`, `small_object_allocator`, and `task_group_context`.
- `invoke_helper` peels the variadic pack to detect whether the last argument is a context or just another callable.

Risks:
- Variadic parsing is template-based rather than tagged; misuse depends on overload resolution with the last argument.
- Subroot lifetime is manual via `ref_count`; correctness depends on every path calling `release`.
- No explicit ordering or affinity guarantees; this is purely parallel fan-out/fan-in.

Study notes:
- Implementation prefers a trinary decomposition: a subroot handles three functions, then recursion continues on the remainder.
- The single- and two-/three-function paths avoid heap subroots and use simpler spawning patterns.
- This header is mostly algorithm machinery; no hidden runtime calls beyond generic tasking.

## `sources/mold/third-party/tbb/include/oneapi/tbb/parallel_pipeline.h`

Purpose: public pipeline algorithm API based on type-safe filter composition.

Important symbols/configuration:
- `filter_mode` enum: `parallel`, `serial_in_order`, `serial_out_of_order`.
- `filter<InputType, OutputType>` wraps a `filter_node_ptr` chain and supports construction from a body plus mode.
- `make_filter(...)` creates typed filters, with an overload deducing `filter_input<Body>` / `filter_output<Body>`.
- `operator&` composes adjacent filters into a new chain.
- `parallel_pipeline(max_tokens, filter_chain[, context])` executes the composed chain; variadic overload composes filters on the fly.

Dependencies/integration:
- Uses internal pipeline filter machinery from `detail/_pipeline_filters.h`.
- Actual execution is delegated to exported runtime function `r1::parallel_pipeline(task_group_context&, size_t, const d1::filter_node&)`.
- Uses `task_group_context` for cancellation/lifetime control.

Risks:
- Default-constructed filters are invalid in composition; assertions enforce this.
- The visible API is value-semantics over internal heap-allocated nodes, so performance/lifetime depend on `filter_node_ptr` behavior defined elsewhere.
- Behavior of serial vs out-of-order processing is encoded as flag bits from `base_filter`.

Study notes:
- This header is intentionally thin: most interesting behavior is in `_pipeline_filters.h` and the runtime entry point.
- The template deduction guide makes `filter(mode, body)` usable directly in C++17+.
