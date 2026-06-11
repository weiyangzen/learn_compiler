## `sources/mold/third-party/tbb/include/oneapi/tbb/concurrent_unordered_set.h`
- Purpose: public oneTBB wrapper that instantiates unordered concurrent set semantics on top of `detail::d2::concurrent_unordered_base`. It defines both unique-key and multi-key variants without adding storage logic itself.
- Important symbols: `concurrent_unordered_set_traits` maps `key_type` and `value_type` to the same `Key`, exposes `hash_compare_type`, and toggles `allow_multimapping`. `concurrent_unordered_set` and `concurrent_unordered_multiset` mostly re-export base typedefs and constructors. `merge(...)` overloads delegate to `internal_merge` across set/multiset combinations.
- Configuration/details: C++17 deduction guides are guarded by `__TBB_CPP17_DEDUCTION_GUIDES_PRESENT`, with SFINAE filtering for iterator/allocator/hash ambiguity. There is an Apple Clang 10-specific explicit deduction guide workaround.
- Dependencies: relies directly on `_concurrent_unordered_base.h`, namespace injection support, and `tbb_allocator.h`.
- Integration role: this is the ABI-facing container header users include; behavior, memory ordering, and bucket/list mechanics all live in `_concurrent_unordered_base.h`.
- Risks: almost all correctness depends on the base implementation; `merge` is only as safe as `internal_merge`, and the exposed API makes no extra safety checks. Deduction guides are dense and compiler-sensitive.
- Study notes: read this header mainly as API shaping. The real data structure and concurrency model are in `_concurrent_unordered_base.h`.

## `sources/mold/third-party/tbb/include/oneapi/tbb/concurrent_vector.h`
- Purpose: segmented growable vector supporting concurrent append/grow patterns, parallel iteration ranges, and random-access iteration over non-contiguous storage.
- Important symbols: `vector_iterator` caches a segment-local pointer plus global index and invalidates cache at segment boundaries via `is_first_element_in_segment`. `concurrent_vector` privately inherits `segment_table<...>` and exposes `grow_by`, `grow_to_at_least`, `push_back`, `emplace_back`, `range`, `reserve`, `resize`, and `shrink_to_fit`.
- Storage model: data is split into exponentially sized segments; the first block can coalesce early segments. `my_size` is atomic and used heavily for optimistic growth. `embedded_table_num_segments = 3` keeps a small inline segment table before long-table expansion.
- Concurrency mechanics: `internal_grow_by_delta` uses `fetch_add`; `internal_grow_to_at_least` uses CAS and then waits for segment allocation completion. Segment creation and table extension use atomics plus spin waiting. Reads use `internal_subscript` / `internal_subscript_with_exceptions`.
- Exception handling: many constructors and copy/move helpers use `try_call(...).on_exception(...)`; partially constructed slots are zeroed with `memset`, which is a notable implementation choice.
- Dependencies: `_segment_table.h`, `_allocator_traits.h`, `_containers_helpers.h`, `_utils.h`, `_assert.h`, `blocked_range.h`, and `cache_aligned_allocator.h`.
- Integration role: core concurrent sequence container for algorithms that need stable index-based growth without vector-style relocation. `range_type`/`const_range_type` connect it to TBB parallel algorithms.
- Risks: unsafe if users assume full STL `std::vector` mutation semantics; the design is append/grow-centric. `zero_unconstructed_elements` assumes byte-zeroing is acceptable for unconstructed storage bookkeeping. Segment compaction and first-block rewrites are intricate and worth close audit.
- Study notes: focus on `create_segment`, `internal_grow*`, `internal_resize`, and `internal_compact`; those define correctness, memory layout, and exception recovery.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_aggregator.h`
- Purpose: serializes many concurrent operations through a single handler thread using a lock-free pending list plus a single active handler token.
- Important symbols: `aggregated_operation<Derived>` provides atomic `status` and `next`. `aggregator_generic<OperationType>::execute` pushes an op onto `pending_operations`; the first producer becomes handler, later producers either wait or return depending on `status`/lifetime. `aggregator<HandlerType, OperationType>` stores the handler functor. `aggregating_functor` adapts member `handle_operations`.
- Concurrency mechanics: producer insertion is CAS on `pending_operations`. Handler ownership is controlled by `handler_busy`, with `spin_wait_until_eq` and `pending_operations.exchange(nullptr)` handing off the mailbox.
- Lifetime rule: `long_life_time=false` explicitly allows the operation object to die during handling; waiting on such ops is invalid. That is an important contract for any caller building on this primitive.
- Dependencies: `_assert.h`, `_utils.h`, `<atomic>`, and optionally `profiling.h` for ITT annotations.
- Integration role: reusable internal batching primitive for container/node implementations that can aggregate mutations to reduce contention.
- Risks: correctness depends on handlers setting non-zero `status` for blocking ops. The lifetime contract is sharp-edged and easy to misuse.
- Study notes: this file is about concurrency protocol, not container semantics. Track the handoff between `pending_operations`, `handler_busy`, and op `status`.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_aligned_space.h`
- Purpose: raw aligned storage for `N` objects of `T` without constructing or destroying them.
- Important symbols: `aligned_space<T, N>` stores `alignas(alignof(T)) std::uint8_t aligned_array[N * sizeof(T)]`; `begin()` and `end()` return `T*` via `punned_cast`.
- Dependencies: `<cstddef>` and `_template_helpers.h` for `punned_cast`.
- Integration role: small utility for placement-new based internals needing stack/embedded storage with correct alignment.
- Risks: no lifetime management; callers must manually construct/destroy objects and avoid aliasing/lifetime misuse.
- Study notes: very small but foundational for low-level storage patterns elsewhere in TBB.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_allocator_traits.h`
- Purpose: wraps `std::allocator_traits` with compatibility shims and helper functions for allocator propagation rules.
- Important symbols: `allocator_traits<Allocator>` adds `is_always_equal` fallback for pre-C++17 and `rebind_traits<T>`. Helper functions `copy_assign_allocators`, `move_assign_allocators`, and `swap_allocators` dispatch on `propagate_on_container_*`.
- Configuration: `is_always_equal_detector` is compiled only when `__TBB_CPP17_ALLOCATOR_IS_ALWAYS_EQUAL_PRESENT` is absent.
- Dependencies: `_config.h`, `_template_helpers.h`, `<memory>`, `<type_traits>`.
- Integration role: central glue for all container move/copy/swap behaviors, especially when allocator equality determines whether nodes/segments can be stolen.
- Risks: container correctness during move/swap often hinges on these traits; wrong allocator propagation assumptions can cause deallocation mismatches.
- Study notes: pair this with move/swap code in containers like `_concurrent_unordered_base.h` and `_concurrent_skip_list.h`.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_assert.h`
- Purpose: defines TBB assertion API and macros, with separate handling for TBB malloc builds versus normal TBB.
- Important symbols: exported `assertion_failure(...)`; macros `__TBB_ASSERT_RELEASE`, `__TBB_ASSERT`, and `__TBB_ASSERT_EX`.
- Configuration: behavior depends on `__TBBMALLOC_BUILD` and `TBB_USE_ASSERT`. In non-assert builds, `__TBB_ASSERT` is a no-op and `__TBB_ASSERT_EX` preserves expression evaluation shape to suppress warnings.
- Dependencies: `_config.h`.
- Integration role: common diagnostic surface across the entire library, including internal consistency checks in concurrent containers.
- Risks: many safety checks disappear in release builds, so assertions document invariants more than enforce runtime safety.
- Study notes: when reading other files, asserted conditions often reveal the intended synchronization or structural invariant.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_attach.h`
- Purpose: defines a tag type `attach`.
- Important symbols: `tbb::detail::d1::attach`.
- Dependencies: `_config.h`, though this header itself uses no config macros.
- Integration role: likely a marker/tag-dispatch token used elsewhere for attach-style constructors or APIs.
- Risks: none in this file; meaning depends entirely on consuming code not shown here.
- Study notes: treat as a semantic tag, not a behavior-bearing type.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_concurrent_queue_base.h`
- Purpose: internal implementation of concurrent queue storage, page management, tickets, and iteration.
- Important symbols: `micro_queue<T, Allocator>` is the per-lane queue with `padded_page`, `push`, `pop`, `assign`, `clear`, and invalidation logic. `concurrent_queue_rep<T, Allocator>` stripes traffic across `n_queue = 8` micro-queues using `index(k) = k * phi % n_queue`. `micro_queue_pop_finalizer` finalizes pop progress and page reclamation. `concurrent_queue_iterator_base` and `concurrent_queue_iterator` traverse a stable snapshot-like page chain.
- Storage/concurrency model: ticket counters (`head_counter`, `tail_counter`) order operations; each page holds `items_per_page` elements and a bitmask indicating constructed entries. Push allocates pages lazily and advances `tail_counter`; pop waits for `head_counter` then checks mask presence. Invalid pages are represented by pointer value `1`.
- Exception handling: failed page allocation increments `n_invalid_entries` and invalidates the page stream. Push construction uses RAII rollback to mark invalid entries and advance counters correctly.
- Dependencies: `_utils.h`, `_exception.h`, `_machine.h`, `_allocator_traits.h`, `profiling.h`, `spin_mutex.h`, `cache_aligned_allocator.h`, `<atomic>`.
- Integration role: low-level engine behind higher-level concurrent queue containers, balancing throughput with page-local locking instead of fully lock-free per-item algorithms.
- Risks: sentinel pointer `reinterpret_cast<padded_page*>(1)` is a non-portable but deliberate internal convention. Correctness depends on ticket arithmetic, `n_invalid_entries`, and strong assumptions that source queues are not concurrently modified during `assign`.
- Study notes: focus on `prepare_page`, `push`, `pop`, and `concurrent_queue_rep::empty/size`; they define observable behavior and failure semantics.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_concurrent_skip_list.h`
- Purpose: internal concurrent ordered container core used by TBB concurrent map/set-style APIs.
- Important symbols: `skip_list_node<Value, Allocator>` stores an in-node value plus variable-height atomic forward-pointer tower. `skip_list_iterator` is forward-only over level 0. `concurrent_skip_list<Traits>` implements insert/emplace/find/bounds/equal_range/unsafe_erase/extract/merge/swap/range. `concurrent_geometric_level_generator<32>` produces random node heights using thread-local RNG.
- Data structure: head node has `max_level`; value nodes get random heights. `my_head_ptr`, `my_size`, and `my_max_height` are atomic. Insertion first links level 0 by CAS, then stitches upper levels, updating `my_max_height` as needed.
- Traits-driven behavior: `Traits` provides allocator, comparator, value/key extraction, `allow_multimapping`, and max level. Transparent lookup is enabled through `comp_is_transparent` machinery.
- Unsafe operations: `unsafe_erase` and `unsafe_extract` mutate by rewiring predecessor arrays without synchronization guarantees for concurrent erasure; the name is literal.
- Dependencies: `_range_common.h`, `_allocator_traits.h`, `_node_handle.h`, `_containers_helpers.h`, `_assert.h`, `_exception.h`, `enumerable_thread_specific.h`, standard atomics/algorithms/random.
- Integration role: shared ordered-concurrent base, analogous to `_concurrent_unordered_base.h` for hash containers.
- Risks: insert is carefully concurrent, but erase/clear are explicitly not thread-safe. Multi-key ordering uses `index_number` to stabilize equivalent keys; that logic is subtle. `concurrent_geometric_level_generator` hardcodes `max_level == 32`.
- Study notes: read `internal_insert_node`, `fill_prev_curr_arrays`, `internal_get_bound`, and `internal_extract` to understand correctness and concurrency limits.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_concurrent_unordered_base.h`
- Purpose: split-ordered-list-based concurrent hash container core for unordered set/map variants.
- Important symbols: `list_node` and `value_node` form a single linked ordered list keyed by split-order hash keys. `solist_iterator` skips dummy bucket nodes. `concurrent_unordered_base<Traits>` exposes standard unordered-container APIs plus unsafe bucket iteration and node-handle support. Nested `unordered_segment_table` manages bucket-to-dummy-node pointers.
- Data structure: buckets are initialized lazily. Real elements use `split_order_key_regular(reverse_bits(hash) | 1)`; bucket dummies use the same reversed hash with low bit cleared. The global list is ordered by split-order key, which lets bucket expansion happen without relocating existing nodes.
- Concurrency mechanics: inserts prepare/init bucket ancestors, search from the bucket dummy, and CAS-link a new node. `my_bucket_count` and `my_size` are atomic; rehash/reserve only grow the bucket count and do not relocate nodes. `my_segments` is a segment table of atomic node pointers.
- Traits-driven behavior: `Traits` supplies `value_type`, `key_type`, allocator, `hash_compare_type`, `get_key`, and `allow_multimapping`.
- Unsafe operations: `unsafe_erase`, `unsafe_extract`, and merge logic assume no conflicting concurrent modifications to source/target structural relationships.
- Dependencies: `_range_common.h`, `_containers_helpers.h`, `_segment_table.h`, `_hash_compare.h`, `_allocator_traits.h`, `_node_handle.h`, `_assert.h`, `_utils.h`, `_exception.h`, plus standard `<atomic>`, `<algorithm>`, etc.
- Integration role: foundational engine for `concurrent_unordered_set` and likely map variants; public wrappers mostly expose this implementation.
- Risks: structural complexity is high. Erase/extract are explicitly unsafe under concurrent mutation. `rehash` changes logical bucket count only; readers expecting classic rehash relocation semantics may misunderstand behavior. Split-order bookkeeping and dummy-node initialization are key correctness hotspots.
- Study notes: prioritize `internal_insert`, `init_bucket`, `search_after`, `internal_find`, `internal_equal_range`, and `internal_merge`. They explain the split-ordered design.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_config.h`
- Purpose: central compile-time feature/configuration header for TBB. It is macro-only policy infrastructure.
- Important symbols/configuration: calling convention macros (`__TBB_EXPORTED_FUNC`, `__TBB_EXPORTED_METHOD`), language level macros (`__TBB_CPP14_PRESENT`, etc.), compiler/library version detection (`__TBB_GCC_VERSION`, `__TBB_GLIBCXX_VERSION`, `__TBB_CLANG_VERSION`), debug/assert/profiling defaults (`TBB_USE_DEBUG`, `TBB_USE_ASSERT`, `TBB_USE_PROFILING_TOOLS`), exception support (`TBB_USE_EXCEPTIONS`), architecture/OS selectors, feature-detection macros for deduction guides, concepts, comparisons, nodiscard/fallthrough, sanitizer detection, preview feature toggles, deprecation annotations, and allocator/library bug workarounds.
- Dependencies: `<cstddef>`, optional `<version>`, and `_export.h`.
- Integration role: almost every TBB header keys behavior off these macros. It directly shapes ABI/export attributes, feature availability, implicit library linkage on MSVC, and conditional compilation for many container APIs.
- Risks: this file is a major portability surface. Small macro changes can alter API presence, exception behavior, or linkage. There are many compiler-version-specific branches and bug workarounds.
- Study notes: when a public header conditionally exposes deduction guides, concepts, or diagnostics, the controlling macro is usually defined here.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_containers_helpers.h`
- Purpose: small type-trait utilities for containers, especially transparent lookup and iterator detection.
- Important symbols: `comp_is_transparent`, `has_transparent_key_equal`, `is_iterator_impl`, `is_input_iterator`, and C++17 variable template `is_input_iterator_v`.
- Behavior: `has_transparent_key_equal` validates a hasher-provided `transparent_key_equal` and enforces that `KeyEqual` matches either `std::equal_to<Key>` or the transparent type.
- Dependencies: `_template_helpers.h`, `_allocator_traits.h`, `<type_traits>`, `<memory>`, `<functional>`.
- Integration role: used by concurrent ordered/unordered containers to enable heterogeneous lookup and deduction-guide SFINAE.
- Risks: transparent-lookup support is strict; mismatched `KeyEqual`/hasher contracts trigger `static_assert`.
- Study notes: this is small but explains the `is_transparent`-based overload sets seen in the container headers.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_exception.h`
- Purpose: declares TBB exception IDs, exported exception classes, and a centralized throw helper.
- Important symbols: `exception_id` enum includes container-relevant values such as `bad_last_alloc`, `out_of_range`, `reservation_length_error`, and `invalid_load_factor`. Exported classes: `bad_last_alloc`, `user_abort`, `missing_wait`, `unsafe_wait`. `r1::throw_exception(exception_id)` centralizes throwing.
- Dependencies: `_config.h`, `<new>`, `<exception>`, `<stdexcept>`.
- Integration role: internal code uses lightweight IDs instead of throwing concrete exceptions inline, reducing template bloat and decoupling headers from throwing codegen.
- Risks: actual mapping from `exception_id` to thrown type/message is outside this file; readers need implementation sources for exact runtime behavior.
- Study notes: when container code calls `throw_exception(exception_id::...)`, this header defines the contract but not the implementation.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_export.h`
- Purpose: defines symbol visibility/export macros for TBB component builds.
- Important symbols: `__TBB_EXPORT` platform mapping, and build-conditioned `TBB_EXPORT`, `TBBMALLOC_EXPORT`, `TBBMALLOCPROXY_EXPORT`, `TBBBIND_EXPORT`.
- Platform behavior: MinGW uses `__declspec(dllexport)`, Unix/macOS use default visibility attribute, Windows relies more on `.def` files and leaves `__TBB_EXPORT` empty there.
- Dependencies: none besides preprocessor environment.
- Integration role: consumed by declarations in headers like `_assert.h` and `_exception.h` to keep shared-library symbols visible.
- Risks: incorrect build macro setup changes exported ABI surface.
- Study notes: simple but ABI-relevant; this header underpins all exported function/class declarations.

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_body_impl.h`
- Purpose: internal type-erased body wrappers and helper task classes for flow graph nodes.
- Important symbols: `Policy<>` and `has_policy<>` meta-helpers; `graph_policy_namespace` policy tags including `rejecting`, `reserving`, `queueing`, `lightweight`, and `key_matching`. Body abstractions: `input_body`, `function_body`, `multifunction_body`, `type_to_key_function_body` plus `*_leaf` implementations that store concrete functors. Task wrappers: `forward_task_bypass`, `apply_body_task_bypass`, `input_node_task_bypass`. `threshold_regulator` adapts decrement messages for limiter-like nodes.
- Behavior: wrappers clone and invoke arbitrary user bodies through virtual interfaces. Several specializations handle `continue_msg` efficiently. Task bypass classes call node methods and normalize `SUCCESSFULLY_ENQUEUED` to `nullptr`.
- Configuration: directly depends on `__TBB_PREVIEW_FLOW_GRAPH_TRY_PUT_AND_WAIT` and `__TBB_requires` concept-style constraints. The header must only be included through `flow_graph.h`.
- Dependencies: assumes surrounding `tbb::detail::d2` context from `flow_graph.h`; also relies on graph/task/message types not defined here.
- Integration role: key runtime plumbing between user-provided node bodies and internal graph scheduling/task execution.
- Risks: heavy template/virtual layering means subtle ABI and ownership interactions. Many referenced types are external to this snippet, so full behavior needs surrounding flow graph definitions.
- Study notes: separate this into two concerns: body type erasure and task scheduling adapters. The policy tags are compile-time configuration for graph node templates.
