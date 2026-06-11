## `sources/mold/third-party/tbb/src/tbb/profiling.cpp`
- Purpose: oneTBB runtime bridge to Intel ITT instrumentation. Under `__TBB_USE_ITT_NOTIFY`, it lazily loads the ITT library, creates domains/string handles, and exposes wrappers for sync/task/region/metadata/relation events; otherwise all APIs compile to no-ops.
- Important symbols/config: `ITT_Present`, `ITT_InitializationDone`, `tbb_domains`, `strings_for_itt`, `ITT_DoUnsafeOneTimeInitialization`, `ITT_DoOneTimeInitialization`, `get_itt_domain`, exported wrappers like `itt_task_begin/end`, `itt_region_begin/end`, `itt_metadata_*`, `itt_relation_add`. Domain set is `MAIN/FLOW/ALGO`; resource strings come from `_string_resource.h`.
- Dependencies/integration/risk: depends on `itt_notify.h`, `main.h`, `__TBB_load_ittnotify`, `__TBB_InitOnce`, and TBB config headers. This is central plumbing for scheduler/mutex/task profiling across the runtime. Risks are mostly initialization-order and partial-thread-safety concerns: one path is explicitly “thread-unsafe” and relies on the outer lock discipline; `get_itt_domain` may trigger init on first use; null-domain checks make profiling optional rather than required.

## `sources/mold/third-party/tbb/src/tbb/queuing_rw_mutex.cpp`
- Purpose: queue-based reader/writer mutex implementation with fair handoff, reader chaining, upgrade/downgrade support, and detailed memory-order control.
- Important symbols/config: `tricky_atomic_pointer` packs low-bit flags into `scoped_lock*`; `state_t_flags` encodes writer/reader/upgrade states; `queuing_rw_mutex_impl::{acquire,try_acquire,release,upgrade_to_writer,downgrade_to_reader}` implement the algorithm; internal per-node lock uses `my_internal_lock` with `RELEASED/ACQUIRED`.
- Dependencies/integration/risk: depends on `oneapi/tbb/queuing_rw_mutex.h`, `_assert.h`, `_utils.h`, and ITT hooks. This is a core synchronization primitive used via exported C++ ABI wrappers at file end. Major risk is algorithm fragility: comments warn structure matters and changes should be modeled with SPIN; correctness depends on pointer tagging, release sequences, and carefully placed acquire/release/seq_cst operations. Good study targets are writer release, reader unlinking, and upgrade waiter transitions.

## `sources/mold/third-party/tbb/src/tbb/rml_base.h`
- Purpose: stable base ABI for RML (Resource Management Layer) client/server interaction, independent of TBB-specific extensions.
- Important symbols/config: abstract interfaces `versioned_object`, `client`, `server`, `factory`; `job` tag type; `factory::status_type`; `RML_PURE` macro optionally injects a custom pure-virtual handler; platform-specific `library_handle` type and `execution_resource_t` on Windows.
- Dependencies/integration/risk: used as the contract beneath `rml_tbb.h/.cpp` and thread-dispatcher/RML server setup. The interface is intentionally conservative because adding virtuals would break ABI for derived classes. Study note: lifetime requirements are explicit, especially that `client` must outlive `acknowledge_close_connection`.

## `sources/mold/third-party/tbb/src/tbb/rml_tbb.cpp`
- Purpose: TBB-side dynamic loader for the external RML server library and symbols.
- Important symbols/config: `RML_SERVER_NAME` selects `irml`/`libirml` filename by OS and debug mode; `CLIENT_VERSION = 2`; `FACTORY::open/close/make_server` load `__RML_open_factory`, `__RML_close_factory`, `__TBB_make_rml_server`, and `__TBB_call_with_my_server_info`, using weak symbols when available.
- Dependencies/integration/risk: depends on `rml_tbb.h`, `dynamic_link.h`, and weak-symbol support macros. It is the runtime boundary between TBB and the resource manager implementation. Risk areas are dynamic-link failure (`st_not_found`), platform filename mismatches, and implicit ABI assumptions around function signatures/version compatibility.

## `sources/mold/third-party/tbb/src/tbb/rml_tbb.h`
- Purpose: TBB-specific RML interfaces layered on top of `rml_base.h`.
- Important symbols/config: `tbb_server` extends `::rml::server` with `adjust_job_count_estimate` and Windows external-thread registration APIs; `tbb_client` adds `process(job&)`; `tbb_factory` stores function pointers for `make_server` and server-info callback and exposes `open/make_server/close`.
- Dependencies/integration/risk: used by `thread_dispatcher` via `governor::create_rml_server`. This is the typed boundary between TBB scheduler control and the generic RML layer. ABI risk is high because these are virtual interfaces plus dynamically loaded routines.

## `sources/mold/third-party/tbb/src/tbb/rml_thread_monitor.h`
- Purpose: platform-abstracted monitor for blocking/waking a single waiter plus portable thread creation/join/detach helpers for RML internals.
- Important symbols/config: `thread_monitor` wraps `binary_semaphore` and `my_notified` to prevent double notification; `launch/join/detach_thread` are specialized for WinAPI or POSIX; `AVOID_64K_ALIASING` mitigates Windows stack aliasing.
- Dependencies/integration/risk: depends on OS threading APIs, `semaphore.h`, `itt_notify.h`, and `handle_perror`. Integration role is low-level worker-thread lifecycle management. Risks: `wait()` assumes at most one waiter; POSIX thread launch retries `EAGAIN` but otherwise throws via `handle_perror`; on Windows there are special processor-group and Windows Store paths.

## `sources/mold/third-party/tbb/src/tbb/rtm_mutex.cpp`
- Purpose: speculative mutex using hardware transactional memory (RTM) with fallback to a real lock.
- Important symbols/config: `rtm_mutex_impl::{acquire,try_acquire,release}`, `retry_threshold = 10`, transaction helpers from `_rtm_mutex.h` (`begin_transaction`, `abort_transaction`, `end_transaction`, flags like `speculation_retry`), and `governor::speculation_enabled()`.
- Dependencies/integration/risk: depends on RTM intrinsics abstraction, governor policy, and underlying real mutex inside `d1::rtm_mutex`. Integration is a performance-oriented mutex variant; lock state lives in `m_flag` plus `scoped_lock::m_transaction_state`. Risk: correctness depends on aborting if `m_flag` is seen inside the transaction; speculative path can be disabled or fail frequently, so callers must tolerate fallback behavior.

## `sources/mold/third-party/tbb/src/tbb/rtm_rw_mutex.cpp`
- Purpose: RTM-enhanced reader/writer mutex with speculative readers/writers and real `spin_rw_mutex`-style fallback.
- Important symbols/config: `retry_threshold_read/write`, `acquire_writer`, `acquire_reader`, `try_acquire_*`, `upgrade`, `downgrade`, `release`; states distinguish transacting vs real reader/writer. `write_flag` is a second signal used to abort transactional readers when a real writer acquires.
- Dependencies/integration/risk: depends on `_rtm_rw_mutex.h`, governor speculation policy, and the underlying real RW lock state `m_state`. Integration role is a specialized synchronization primitive. Risks are state-machine complexity around upgrade/downgrade and the split between `m_state` and `write_flag`; real writer acquisition intentionally sets `write_flag` after lock acquisition to “shoot down” transactors.

## `sources/mold/third-party/tbb/src/tbb/scheduler_common.h`
- Purpose: central internal scheduler header shared across dispatcher/arena/task/context code. It defines common types, helpers, pause/backoff logic, exception plumbing, task metadata accessors, and resumable-task scaffolding.
- Important symbols/config: `scheduler_mutex_type`, `execution_data_ext`, `task_accessor`, `context_guard_helper`, `prolonged_pause`, `stealing_loop_backoff`, global cancellation-propagation epoch/mutex declarations, `tbb_exception_ptr`, poison helpers, `suspend_point_type`, and `task_dispatcher` declaration with its core fields.
- Dependencies/integration/risk: heavily depends on TBB task/context/machine/governor/co-routine internals and ITT. This is a high-fanout hub: task execution, isolation, critical tasks, resumable stacks, cancellation, and allocator helpers all flow through here. Risk is architectural coupling: many ABI-relevant layout/details (`task_dispatcher`, `task_accessor` using reserved task bytes, suspend stack states) are assumed across multiple translation units.

## `sources/mold/third-party/tbb/src/tbb/semaphore.cpp`
- Purpose: Windows `binary_semaphore` implementation that opportunistically upgrades to SRW lock APIs via dynamic linking, with event-based fallback.
- Important symbols/config: `__TBB_init_binsem`, `__TBB_acquire_binsem`, `__TBB_release_binsem`, `SRWLLinkTable`, `init_concmon_module`, and `concmon_module_inited`. If SRW functions load, ctor does an extra `P()` to move the SRW-backed primitive into the expected initial state.
- Dependencies/integration/risk: depends on `semaphore.h`, `dynamic_link.h`, `tbb_misc.h`, Windows primitives, and `atomic_do_once`. Integration role is low-level support for `binary_semaphore` users such as monitors. Risk: behavior differs between fallback/event and SRW modes, so constructor/destructor paths are asymmetric.

## `sources/mold/third-party/tbb/src/tbb/semaphore.h`
- Purpose: cross-platform counting semaphore and performance-focused binary semaphore abstractions.
- Important symbols/config: platform-specific `semaphore` implementations for Windows, Apple GCD, and POSIX `sem_t`; futex support on Unix via `__TBB_USE_FUTEX`; `binary_semaphore` variants for Win/Event, Win/SRW, Apple alias, Unix futex, and Unix sem_t.
- Dependencies/integration/risk: this header is foundational for monitors and thread coordination. Futex `binary_semaphore` uses a 3-state integer (`0` open, `1` closed/no waiters, `2` closed/maybe waiters) based on Drepper’s pattern. Risk areas are platform divergence and subtle semantics of `binary_semaphore`: its `P/V` polarity is inverted relative to a counting semaphore’s initial value expectations.

## `sources/mold/third-party/tbb/src/tbb/small_object_pool.cpp`
- Purpose: fast per-thread small-object allocator with private/public freelists for task/runtime objects.
- Important symbols/config: exported `allocate/deallocate` overloads choose pool from `execution_data_ext` or `governor::get_thread_data`; `small_object_pool_impl::allocate_impl`, `deallocate_impl`, `destroy`, `cleanup_list`; `dead_public_list` sentinel marks teardown.
- Dependencies/integration/risk: depends on cache-aligned allocation, `thread_data`, `task_dispatcher`, and governor TLS. Integration role is allocator backend for small runtime objects such as proxies/reference vertices. Risks: cross-thread frees go through `m_public_list`; pool destruction uses counters plus sentinel state, so lifetime bugs would be severe. Study note: small allocations are returned as raw uninitialized memory after explicitly destroying the placeholder `small_object`.

## `sources/mold/third-party/tbb/src/tbb/small_object_pool_impl.h`
- Purpose: declaration/layout for the small-object pool implementation.
- Important symbols/config: fixed `small_object_size = 256`, internal singly linked `small_object`, per-thread `m_private_list`, shared atomic `m_public_list`, `m_private_counter`, `m_public_counter`, and private destructor.
- Dependencies/integration/risk: included by `thread_data.h` and implemented in `small_object_pool.cpp`. Layout uses `alignas(max_nfs_size)` to separate hot/shared lists. Risk/study note: the class is self-destroying via `destroy()`; callers must not stack-allocate or directly delete it.

## `sources/mold/third-party/tbb/src/tbb/task.cpp`
- Purpose: implementations for resumable-task API hooks and thread-local wait-tree/reference helpers.
- Important symbols/config: under `__TBB_RESUMABLE_TASKS`, defines `suspend`, `resume`, `current_suspend_point`, coroutine creation/reuse (`create_coroutine`), `task_dispatcher::{internal_suspend,suspend,resume,do_post_resume_action}`; always defines `notify_waiters` and `get_thread_reference_vertex`.
- Dependencies/integration/risk: depends on `scheduler_common.h`, `arena`, `thread_data`, `task_dispatcher`, `waiters`, and ITT. Integration role is stack switching / post-resume orchestration plus per-thread reference-vertex caching. Risks: resumable path mutates `thread_data` ownership across stack switches, and comments repeatedly warn not to access objects after resume because control may transfer and objects may be destroyed.

## `sources/mold/third-party/tbb/src/tbb/task_dispatcher.cpp`
- Purpose: exported task submission/dispatch entrypoints that connect user-visible task APIs to arena/slot/mailbox machinery.
- Important symbols/config: `spawn`, `submit`, `execute_and_wait`, `wait`, `execution_slot`, `current_context`; helper `spawn_and_notify`; resumable-task support includes `co_local_wait_for_all`, suspend-point initialization, and coroutine wait loop.
- Dependencies/integration/risk: depends on `task_dispatcher.h`, `waiters.h`, governor TLS, `arena_slot`, `task_proxy`, `small_object_allocator`, and critical-task streams. Integration role is the execution gateway into the scheduler. Risks: proxy-task path hands task ownership to mailbox/outbox and local pool simultaneously; comments note tasks may be destroyed by another thread immediately after mailing.

## `sources/mold/third-party/tbb/src/tbb/task_dispatcher.h`
- Purpose: inline-heavy core of task dispatch, steal/receive logic, critical-task handling, mailbox extraction, and suspend-point execution.
- Important symbols/config: `get_self_recall_task`, `suspend_point_type::resume_task::execute`, `task_dispatcher::{get_inbox_or_critical_task,get_stream_or_critical_task,steal_or_get_critical,receive_or_steal_task,local_wait_for_all,get_critical_task,get_mailbox_task}` plus constructor/can_steal helpers.
- Dependencies/integration/risk: tightly coupled to `arena`, `arena_slot`, `mailbox`, `waiters`, `thread_control_monitor`, `global_control`, and ITT. This is the scheduler hot path: it drives local execution, remote stealing, observer notifications, exception capture/cancellation, and critical-task admission. Risk is high due to stateful interaction between `execution_data_ext`, isolation, idle mailbox state, resume tasks, and nested dispatch properties.

## `sources/mold/third-party/tbb/src/tbb/task_group_context.cpp`
- Purpose: task-group context lifecycle, binding, cancellation propagation, exception storage, and floating-point environment capture/copy.
- Important symbols/config: `tbb_exception_ptr::{allocate,destroy,throw_self}` and `task_group_context_impl::{initialize,destroy,bind_to,bind_to_impl,register_with,propagate_task_group_state,cancel_group_execution,reset,capture_fp_settings,copy_fp_settings}`.
- Dependencies/integration/risk: depends on scheduler globals from `scheduler_common.h`, `thread_data`, governor, ITT stack/task-group markers, and allocator helpers. Integration role is cross-thread cancellation and exception transport. Risk: propagation is intentionally optimized for the non-cancellation hot path, so correctness depends on epoch/mutex/list protocols; comments describe nontrivial races around late-bound descendants.

## `sources/mold/third-party/tbb/src/tbb/task_stream.h`
- Purpose: striped queue container for fairness-oriented task streams (resume/fifo/possibly critical) with lane-based push/pop and isolation-aware extraction.
- Important symbols/config: `queue_and_mutex`, population bitmap helpers, lane selectors (`random_lane_selector`, `subsequent_lane_selector`, `preceding_lane_selector`), accessor specializations (`front_accessor`, `back_nonnull_accessor`), and `task_stream` methods `initialize/push/pop/pop_specific/empty`.
- Dependencies/integration/risk: depends on `cache_aligned_allocator`, `mutex`, `scheduler_common.h`, and `FastRandom`. Integration role is arena-global task-stream storage. Risks: lane count is capped by bitmap width and rounded to a power of two; `pop_specific` and `look_specific` can degrade to linear scans and may leave `nullptr` tombstones in queues for isolation filtering.

## `sources/mold/third-party/tbb/src/tbb/tcm.h`
- Purpose: C ABI declaration for TCM permit-management integration.
- Important symbols/config: result codes, permit states/flags, CPU constraints, priority constants, request/permit structs and initializers, callback signature `tcm_callback_t`, opaque `tcm_permit_handle_t`, and exported APIs like `tcmConnect`, `tcmRequestPermit`, `tcmRegisterThread`, `tcmGetVersionInfo`.
- Dependencies/integration/risk: used by `tcm_adaptor.cpp` through dynamic linking. This is binary-interface surface, so struct layout and constants are ABI-sensitive. Study note: permits can carry concurrency arrays and CPU masks, but this subset only shows shape, not implementation.

## `sources/mold/third-party/tbb/src/tbb/tcm_adaptor.cpp`
- Purpose: dynamic-link adaptor from TBB’s permit-manager abstraction to the external TCM library.
- Important symbols/config: dynamically resolved function pointers (`tcm_connect`, `tcm_request_permit`, etc.), `TCMLIB_NAME`, `tcm_client` class, `tcm_adaptor_impl` with demand mutex/client id, `renegotiation_callback`, and `tcm_adaptor::{initialize,is_initialized,print_version,create_client,register_client,adjust_demand}`.
- Dependencies/integration/risk: depends on `pm_client`, `permit_manager`, `dynamic_link.h`, `tcm.h`, and arena concurrency APIs. Integration role is concurrency negotiation: TBB asks TCM for permits, updates arena concurrency from permit data, and registers/unregisters worker threads with TCM. Risks include dynamic-link optionality, permit staleness handling, and lock ordering around `my_demand_mutex` plus per-client permit mutex.

## `sources/mold/third-party/tbb/src/tbb/tcm_adaptor.h`
- Purpose: declaration of `tcm_adaptor` as a `permit_manager` implementation.
- Important symbols/config: virtual overrides `create_client`, `register_client`, `unregister_and_destroy_client`, `set_active_num_workers`, `adjust_demand`; static bootstrap helpers `initialize`, `is_initialized`, `print_version`; storage `cache_aligned_unique_ptr<tcm_adaptor_impl> my_impl`.
- Dependencies/integration/risk: bridges scheduler/arena permit management to TCM when available. The header is small because most behavior is runtime-loaded in the `.cpp`. Risk: adaptor existence alone does not imply connectivity; callers need `is_initialized`/`is_connected`.

## `sources/mold/third-party/tbb/src/tbb/thread_control_monitor.h`
- Purpose: specialized concurrent monitor context types for parking/waking threads waiting on market/arena events, including resumable-task aware resume nodes.
- Important symbols/config: `market_context` tags waiters by unique address plus arena; `resume_node` extends `wait_node<market_context>` and coordinates a two-notify handshake before calling `resume`; `thread_control_monitor` aliases `thread_context` to `sleep_node` and `resume_context` to `resume_node`.
- Dependencies/integration/risk: depends on `concurrent_monitor.h` and scheduler types. Integration role is wait-list infrastructure used by arenas/dispatchers and resumable tasks. Risk: `resume_node::notify` relies on exactly two notifications from different sources; destructor spins if a skipped wakeup is pending, which can expose ordering bugs.

## `sources/mold/third-party/tbb/src/tbb/thread_data.h`
- Purpose: per-thread scheduler state object for workers and external threads, plus per-thread task-group context list management.
- Important symbols/config: `context_list` with `epoch`, `m_mutex`, orphan/destroy logic; `thread_data` fields include arena attachment, mailbox, RNG, observer pointer, `small_object_pool_impl`, `context_list`, optional post-resume action state, and `my_default_context`. Inline helpers attach/detach arena and dispatcher and propagate task-group state.
- Dependencies/integration/risk: depends on `rml_base.h`, scheduler common types, arena/mailbox, intrusive lists, and small-object pool. Integration role is the scheduler’s TLS payload and RML `job`. Risk areas are lifetime/orphan rules for `context_list`, self-owned allocator teardown, and the many raw pointers that are intentionally poisoned on destruction for debug checking.

## `sources/mold/third-party/tbb/src/tbb/thread_dispatcher.cpp`
- Purpose: worker-thread dispatcher that brokers RML jobs into arenas that currently need workers.
- Important symbols/config: ctor creates RML server via `governor::create_rml_server`; manages priority lists of `thread_dispatcher_client`; key methods are `register_client`, `try_unregister_client`, `client_in_need`, `process`, `adjust_job_count_estimate`, `release`, `create_one_job`, `cleanup`, `acknowledge_close_connection`.
- Dependencies/integration/risk: depends on `threading_control`, governor, RML client/server APIs, and arena client wrappers. Integration role is central worker scheduling across multiple arenas. Risks: ABA avoidance for clients via `my_clients_aba_epoch`, potential races between client abandonment and demand changes, and shutdown behavior controlled by `my_join_workers`.

## `sources/mold/third-party/tbb/src/tbb/thread_dispatcher.h`
- Purpose: declaration of `thread_dispatcher`, the TBB-side RML client and multi-arena worker allocator.
- Important symbols/config: inherits `rml::tbb_client`; exposes client registration/unregistration, demand queries, `process`, `release`, and stack-size/hard-limit accessors; internal state includes per-priority intrusive lists protected by `d1::rw_mutex`, ABA epoch, hard worker limit, stack size, and RML server pointer.
- Dependencies/integration/risk: sits between `threading_control`, arenas, and RML. ABI/study note: `version()` returns `0` here, while `rml_tbb.cpp` separately defines `CLIENT_VERSION = 2` for factory negotiation; that split is worth tracing when studying versioning semantics.

## `sources/mold/third-party/tbb/src/tbb/thread_dispatcher_client.h`
- Purpose: thin arena adapter stored in `thread_dispatcher` priority lists.
- Important symbols/config: wraps an `arena&` plus ABA epoch; forwards `try_join`, `is_joinable`, `process`, `priority_level`, `references`, and `has_request`.
- Dependencies/integration/risk: depends only on `arena.h` and intrusive-list node base. Integration role is deliberately minimal: it decouples thread-dispatcher list management from full arena internals. Risk is low; main invariant is that the referenced arena outlives the client node.

## `sources/mold/third-party/tbb/src/tbb/thread_request_serializer.cpp`
- Purpose: serializes aggregate worker-request deltas before forwarding them to `thread_dispatcher`, and layers mandatory-concurrency handling on top.
- Important symbols/config: `thread_request_serializer::{update,set_active_num_workers,limit_delta}` uses `my_pending_delta` as a pseudo-aggregator with base offset; `thread_request_serializer_proxy` tracks `my_num_mandatory_requests`, toggles `my_is_mandatory_concurrency_enabled`, and upgrades its RW lock when enabling/disabling forced worker availability.
- Dependencies/integration/risk: depends on `thread_dispatcher` and TBB mutex/rw_mutex types. Integration role is smoothing concurrent request updates from arenas/permit managers into RML job-count adjustments. Risk: the arithmetic encoding in `my_pending_delta` is non-obvious and size-sensitive; mandatory-concurrency transitions depend on correct upgrade-to-writer behavior.

## `sources/mold/third-party/tbb/src/tbb/thread_request_serializer.h`
- Purpose: declarations for request-aggregation helpers used to manage worker demand.
- Important symbols/config: abstract `thread_request_observer`, concrete `thread_request_serializer` with `my_total_request`, `my_pending_delta`, `my_soft_limit`, and `thread_request_serializer_proxy` with mandatory-request tracking.
- Dependencies/integration/risk: used by higher-level threading-control code to mediate worker-count changes before they hit `thread_dispatcher`. Study note: the design separates ordinary demand aggregation from “mandatory concurrency” so enqueue paths can force at least one worker even when soft limit is zero.
