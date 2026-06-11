## `sources/mold/third-party/tbb/src/tbb/concurrent_monitor.h`
- Purpose: core wait/notify monitor used by TBB internals; manages a waitset of per-thread nodes and supports single, all, predicate-based, and abort wakeups.
- Important symbols: `circular_doubly_linked_list_with_sentinel`, `wait_node<Context>`, `sleep_node<Context>`, `concurrent_monitor_base<Context>`, concrete `concurrent_monitor`.
- Concurrency model: waiters enter via `prepare_wait`, observe `my_epoch`, then `commit_wait` either sleeps or cancels if an event raced in; `notify*` increments `my_epoch` and removes nodes under `concurrent_monitor_mutex`.
- Dependencies: `concurrent_monitor_mutex.h`, `semaphore.h`, `_exception.h` for `user_abort`, `_aligned_space.h` for in-place semaphore storage, atomic/fence helpers.
- Integration role: foundational blocking primitive for address waiters, bounded queues, and market-level monitors; `Context` lets higher layers filter wakeups by metadata.
- Risks: heavy use of relaxed atomics is only correct because list mutation is lock-serialized and explicit fences are inserted; node lifetime is delicate (`sleep_node` destructor consumes skipped wakeups); `base_list::count` is advisory, not a standalone synchronization source.
- Study notes: predicate waits use `guarded_call` so exceptions cancel the wait before propagating; `notify_relaxed` scans from the back, so wake order is not strict FIFO for predicate-based paths.

## `sources/mold/third-party/tbb/src/tbb/concurrent_monitor_mutex.h`
- Purpose: lightweight internal mutex for monitor waitsets, implemented as spin-then-block with either futexes or a lazily constructed semaphore.
- Important symbols: `concurrent_monitor_mutex`, `lock()`, `unlock()`, `destroy()`, `my_flag`, `my_waiters`, `get_semaphore()`.
- Dependencies: `_utils.h` for `timed_spin_wait_until`, `_aligned_space.h`, `semaphore.h`, `<mutex>` for one-time semaphore init.
- Integration role: serializes waitset mutations in `concurrent_monitor_base` without depending on heavier public mutex types.
- Configuration: `__TBB_USE_FUTEX` switches between futex-backed waiting and semaphore-backed waiting; non-futex mode uses static `my_init_mutex`.
- Risks: correctness depends on `destroy()` only running after all users stop; waiter count is approximate and only used as a wakeup hint; `unlock()` relies on `exchange(0)` as the releasing operation before testing waiters.

## `sources/mold/third-party/tbb/src/tbb/def/lin32-tbb.def`
- Purpose: ELF version-script style export list for 32-bit Linux TBB shared objects.
- Important contents: exported mangled C++ ABI symbols grouped by implementation file, plus public version symbols `TBB_runtime_interface_version` and `TBB_runtime_version`.
- ABI detail: 32-bit signatures expose `unsigned int`/`j`-style manglings for allocation sizes, queue counts, and wait/notify APIs.
- Integration role: constrains shared-library symbol visibility so consumers bind only to intended runtime entry points.
- Risks: `local: *;` hides everything else, so mismatches between this file and actual compiled symbols break runtime linking; manual maintenance burden is high when signatures change.

## `sources/mold/third-party/tbb/src/tbb/def/lin64-tbb.def`
- Purpose: Linux 64-bit export map for the TBB runtime.
- Important contents: same functional export surface as the 32-bit map, but mangled names reflect 64-bit `size_t`/`unsigned long`-based signatures.
- ABI detail: size-related exports use `m`/`l` forms instead of 32-bit `j`/`i`, e.g. allocator, bounded queue, arena phase, and address-wait APIs.
- Integration role: keeps the runtime ABI stable and platform-correct for 64-bit ELF linkers/loaders.
- Risks: any signature drift in source without a matching update here causes unresolved symbols or accidental ABI breaks.

## `sources/mold/third-party/tbb/src/tbb/def/mac64-tbb.def`
- Purpose: macOS export list for the TBB dynamic library.
- Important contents: exported symbols mirror Linux 64-bit coverage, but are listed with leading double underscores as Mach-O symbol spellings.
- Configuration note: file comments explicitly warn that the underscore policy is subtle and should ideally be normalized via `__TBB_SYMBOL`.
- Integration role: drives symbol export control on macOS builds, including version symbols `_TBB_runtime_interface_version` and `_TBB_runtime_version`.
- Risks: the comment indicates known ambiguity around underscore handling; wrong spelling here would cause loader-visible symbol mismatches.

## `sources/mold/third-party/tbb/src/tbb/def/win32-tbb.def`
- Purpose: Windows 32-bit `.def` export file with MSVC-decorated symbol names.
- Important contents: decorated exports for runtime services grouped by source file; exception exports list `what()` overrides rather than RTTI/vtable symbols used on ELF/Mach-O.
- ABI detail: names encode 32-bit calling/signature conventions, including `I`/`H`-sized parameters and `PAX`-style pointers.
- Integration role: defines the DLL export table used by linkers and downstream import libraries.
- Risks: decorated names are compiler- and signature-sensitive; any source-level prototype change requires synchronized `.def` updates.

## `sources/mold/third-party/tbb/src/tbb/def/win64-tbb.def`
- Purpose: Windows 64-bit `.def` export table for TBB.
- Important contents: same major API surface as `win32-tbb.def`, but with 64-bit decorated names (`_K`, `_J`, `PEAX`, etc.).
- ABI detail: 64-bit exports cover allocator sizes, pipeline token counts, bounded queue parameters, scheduler handle finalization, and address waiting with widened integer types.
- Integration role: stabilizes the 64-bit DLL ABI and import library surface.
- Risks: as with the 32-bit file, decorated-name drift is easy to introduce and hard to diagnose at runtime.

## `sources/mold/third-party/tbb/src/tbb/dynamic_link.cpp`
- Purpose: shared dynamic loader utility used by TBB and OpenMP RTL to resolve optional runtime dependencies safely.
- Important symbols: `dynamic_link`, `dynamic_load`, `global_symbols_link`, `dynamic_unlink`, `dynamic_unlink_all`, `resolve_symbols`, `weak_symbol_link`, `init_dynamic_link_data`.
- Key behavior: tries three stages in order: global-scope lookup, side-by-side full-path load, then weak-symbol fallback; resolution is all-or-nothing for the requested descriptor set.
- Dependencies: `dynamic_link.h`, `environment.h`, `_template_helpers.h`, `_utils.h`, platform `dlopen`/`LoadLibrary` APIs.
- Integration role: used for optional components such as TBBbind, processor-group APIs, libiomp affinity helpers, and other runtime-coupled features.
- Configuration: gated by `__TBB_DYNAMIC_LOAD_ENABLED`, `__TBB_WEAK_SYMBOLS_PRESENT`, `_WIN32`, `__TBB_WIN8UI_SUPPORT`; loader path data is cached in `ap_data`.
- Risks: hardcoded limits (`n_desc=20`, `MAX_LOADED_MODULES=8`); path capture on POSIX falls back to current working directory for relative `dli_fname`; handle storage is process-global and manual.

## `sources/mold/third-party/tbb/src/tbb/dynamic_link.h`
- Purpose: public internal interface for dynamic symbol resolution.
- Important symbols: `pointer_to_handler`, `dynamic_link_descriptor`, `dynamic_link_handle`, `DLD`/`DLD_NOWEAK`, `DYNAMIC_LINK_*` flags, `dynamic_link_error_t`.
- API contract: resolves the first `required` descriptors atomically from caller perspective; descriptor handlers are only committed if all required symbols are found.
- Dependencies: `_config.h`, `<atomic>`, `<mutex>`, and `<windows.h>` on Windows.
- Integration role: shared descriptor format for all optional-runtime binding tables throughout the TBB sources.
- Risks: documented limit of 20 required descriptors is enforced in implementation, not type system; weak-symbol support changes descriptor layout at compile time.

## `sources/mold/third-party/tbb/src/tbb/environment.h`
- Purpose: tiny helpers for reading boolean and integral environment variables.
- Important symbols: `GetBoolEnvironmentVariable`, `GetIntegralEnvironmentVariable`.
- Behavior: boolean parsing accepts only optional spaces, a single `'1'`, then optional spaces; integral parsing uses `strtol`, rejects negatives, range errors, and trailing non-space text.
- Configuration: Win8 UI builds stub both helpers to `false`/`-1`.
- Integration role: used by initialization and dynamic loading paths for toggles like `TBB_VERSION` and sanitizer-related behavior.
- Risks: no support for common truthy strings (`true`, `yes`); `GetIntegralEnvironmentVariable` uses `long`, so width is platform-dependent.

## `sources/mold/third-party/tbb/src/tbb/exception.cpp`
- Purpose: central exception throwing and error-to-exception conversion logic for the runtime.
- Important symbols: `throw_exception`, `handle_perror`, `bad_last_alloc::what`, `user_abort::what`, `missing_wait::what`, `terminate_on_exception`, GCC rethrow workaround helpers.
- Dependencies: `_exception.h`, `_assert.h`, `_template_helpers.h`, standard exceptions, and optionally `<cxxabi.h>` for the GCC bug workaround.
- Integration role: maps internal `exception_id` values to concrete exceptions and supports no-exception builds by printing and aborting.
- Configuration: `TBB_USE_EXCEPTIONS` switches between real throws and aborts; `__TBB_STD_RETHROW_EXCEPTION_POSSIBLY_BROKEN` enables runtime detection/fix for old libstdc++ behavior.
- Risks: `handle_perror` truncates messages to 255 bytes; the GCC workaround touches ABI internals (`__cxa_get_globals`), so it is tightly coupled to specific libstdc++ versions.

## `sources/mold/third-party/tbb/src/tbb/global_control.cpp`
- Purpose: implements process-wide `global_control` state, including active parallelism, stack size, terminate-on-exception, and scheduler-handle lifetime management.
- Important symbols: `control_storage` hierarchy, `allowed_parallelism_control`, `stack_size_control`, `terminate_on_exception_control`, `lifetime_control`, exported `create`, `destroy`, `global_control_active_value`.
- Dependencies: public `global_control.h`, allocators, `spin_mutex`, `governor.h`, `threading_control.h`, `market.h`, `misc.h`.
- Integration role: bridges user-facing `oneapi::tbb::global_control` objects to runtime knobs, especially `threading_control::set_active_num_workers`.
- Behavior: controls are stored as ordered `std::set`s of active control objects; per-parameter preference rules decide the active value (`min` for allowed parallelism, mostly `max` otherwise).
- Risks: global raw-pointer array `controls[]` requires strict initialization/teardown ordering; `global_control_lock/unlock` manually lock all control mutexes, so lock ordering must remain consistent.

## `sources/mold/third-party/tbb/src/tbb/governor.cpp`
- Purpose: runtime bootstrap/teardown coordinator for TLS, RML server selection, external thread attachment, topology binding, and scheduler-handle finalization.
- Important symbols: `governor::acquire_resources`, `release_resources`, `init_external_thread`, `auto_terminate`, `create_rml_server`, `get`, `finalize`, `system_topology::*`.
- Dependencies: `governor.h`, `threading_control.h`, `main.h`, `thread_data.h`, `market.h`, `arena.h`, `dynamic_link.h`, `concurrent_monitor.h`, `task_dispatcher.h`, public `task_group`, `global_control`, `info`.
- Integration role: this is the main glue between one-time init, per-thread scheduler state, optional TBBbind loading, and exported scheduler-handle APIs.
- Configuration: many OS-specific branches for stack discovery, TLS destructors, dynamic loading, and arena binding (`__TBB_ARENA_BINDING`).
- Risks: external-thread lifecycle is subtle; `finalize()` can throw `unsafe_wait` depending on concurrent state; topology loading depends on optional shared objects and weak symbols with stub fallback.
- Study notes: TBBbind loading prefers `tbbbind_2_5`, then `tbbbind_2_0`, then legacy `tbbbind`; absent library yields one dummy NUMA node/core type.

## `sources/mold/third-party/tbb/src/tbb/governor.h`
- Purpose: declaration of the central runtime governor singleton-like class.
- Important symbols: `governor`, static TLS `theTLS`, RML factory handle, CPU feature flags, thread-data accessors, init/terminate entry points.
- Dependencies: `rml_tbb.h`, `misc.h`, `tls.h`.
- Integration role: gives the rest of the runtime a single access path for per-thread scheduler state, default hardware/page sizing, and runtime feature checks.
- Risks: interface assumes lazy auto-init on first `get_thread_data()`; callers must respect that `terminate_external_thread()` is meaningful only for external-thread state.

## `sources/mold/third-party/tbb/src/tbb/intrusive_list.h`
- Purpose: generic non-owning intrusive doubly linked list utilities.
- Important symbols: `intrusive_list_base`, iterator implementation, `memptr_intrusive_list`, `intrusive_list`.
- Dependencies: `oneapi/tbb/detail/_intrusive_list_node.h`.
- Integration role: reusable internal container for scheduler structures that want zero-allocation list membership.
- Behavior: list uses a sentinel head node and tracks `my_size`; iterators are bidirectional wrappers over raw node pointers.
- Risks: not thread-safe; `memptr_intrusive_list::item()` uses pointer arithmetic through a fabricated address, so it is ABI/layout-sensitive and assumes standard member placement behavior.

## `sources/mold/third-party/tbb/src/tbb/itt_notify.cpp`
- Purpose: loads and initializes Intel ITT instrumentation support when enabled.
- Important symbols: `__TBB_load_ittnotify`, build-dependent initialization hook macros.
- Dependencies: compile-time includes of `tools_api/ittnotify_static.c`; weak `dlopen`/`dlsym` on non-Windows.
- Integration role: runtime entry point used during initialization to turn on synchronization/thread/task profiling hooks.
- Configuration: only compiled under `__TBB_USE_ITT_NOTIFY`; build differs for TBB vs TBB malloc via `__TBB_BUILD` / `__TBBMALLOC_BUILD`.
- Risks: explicitly guards against missing `dlopen` on static binaries because the ITT tool API can crash otherwise.

## `sources/mold/third-party/tbb/src/tbb/itt_notify.h`
- Purpose: declares ITT integration types/macros and abstracts them away when instrumentation is disabled.
- Important symbols: `tchar`, `_T`, `ITT_NOTIFY`, `ITT_SYNC_CREATE`, `ITT_TASK_GROUP`, `ITT_TASK_BEGIN`, `ITT_TASK_END`, `__TBB_load_ittnotify`.
- Dependencies: `_config.h`, vendor `tools_api/ittnotify.h` and legacy headers when enabled.
- Integration role: lets internal code emit ITT events without scattering feature checks.
- Risks: macro-based interface hides side effects and types; Windows temporarily defines/undefines `_T`/`UNICODE`, so include-order discipline matters.

## `sources/mold/third-party/tbb/src/tbb/mailbox.h`
- Purpose: lock-free-ish mailbox for cross-thread task proxy delivery.
- Important symbols: `task_proxy`, `mail_outbox`, `mail_inbox`, `internal_pop`, `push`, `extract_task`.
- Dependencies: cache-aligned allocator, small-object pool, `scheduler_common.h`, atomics.
- Integration role: supports task affinity and remote task handoff between arena slots/workers.
- Behavior: `task_proxy::task_and_tag` encodes both pointer and location bits; outbox is a singly linked queue with atomic tail-link exchange; inbox is a thin consumer view.
- Risks: correctness depends on subtle tag transitions and memory ordering; `mail_outbox::construct()` assumes zeroed storage rather than a normal constructor; queue is not generally reusable outside this exact lifecycle.

## `sources/mold/third-party/tbb/src/tbb/main.cpp`
- Purpose: defines global runtime state storage and the one-time initialization/shutdown flow.
- Important symbols: static storage for `governor`, `threading_control`, context propagation epoch, `__TBB_InitOnce` members, `DoOneTimeInitialization`, Windows `DllMain`.
- Dependencies: `main.h`, `governor.h`, `threading_control.h`, `environment.h`, `market.h`, `tcm_adaptor.h`, `misc.h`, `itt_notify.h`.
- Integration role: owns the global init reference count and invokes resource acquisition, cache-aligned allocator init, RML factory init, ITT init, and version printing.
- Risks: shutdown ordering is delicate, especially on Windows DLL detach; the extra init ref added by `DoOneTimeInitialization()` must be balanced exactly once.

## `sources/mold/third-party/tbb/src/tbb/main.h`
- Purpose: declares the one-time initialization API and the `__TBB_InitOnce` helper type.
- Important symbols: `DoOneTimeInitialization`, `__TBB_InitOnce::{add_ref, remove_ref, lock, unlock, initialization_done}`.
- Dependencies: `governor.h`, `<atomic>`.
- Integration role: provides static-init and lazy-init machinery used by the runtime and ITT setup.
- Risks: comments explicitly rely on assumptions about library loading, destructor timing, and no new initialization after file-scope destruction begins.

## `sources/mold/third-party/tbb/src/tbb/market.cpp`
- Purpose: implements the default permit manager that distributes worker allotments across arenas.
- Important symbols: `market`, `tbb_permit_manager_client`, `register_client`, `unregister_and_destroy_client`, `update_allotment`, `adjust_demand`, `set_active_num_workers`.
- Dependencies: `arena.h`, `market.h`, `cache_aligned_allocate`.
- Integration role: central policy engine mapping total worker budget and per-arena demand/priority into per-arena `set_allotment()` values.
- Behavior: priorities are processed in order, but clients within a priority are served in reverse insertion order; soft limit `0` still grants one worker if mandatory work exists.
- Risks: fairness is policy-driven rather than strict; allotment math uses carried remainder and demand snapshots under one lock, so behavior is deterministic but not obviously intuitive.

## `sources/mold/third-party/tbb/src/tbb/market.h`
- Purpose: declaration of the permit-manager-backed `market`.
- Important symbols: `market` class, `update_allotment`, demand counters, client vectors, `num_priority_levels`.
- Dependencies: public `rw_mutex`, allocators, `task_arena.h`, `permit_manager.h`, `pm_client.h`.
- Integration role: runtime interface between arenas and worker-permit allocation.
- Risks: internal state mixes signed counters for demand and limits; correctness assumes all mutations go through the guarded API.

## `sources/mold/third-party/tbb/src/tbb/market_concurrent_monitor.h`
- Purpose: monitor specialization for market/arena coordination, including resumable-task support.
- Important symbols: `market_context`, `resume_node` under `__TBB_RESUMABLE_TASKS`, `market_concurrent_monitor`.
- Dependencies: `concurrent_monitor.h`, `scheduler_common.h`, atomics.
- Integration role: extends generic monitor wait contexts with `(uniq_addr, arena*)` metadata so higher layers can target wakeups.
- Special behavior: `resume_node::notify()` is intentionally two-phase and only resumes after two notifications, one from the monitor and one from post-resume stack-switch logic.
- Risks: resumable-task path is timing-sensitive; destructor spin-waits for delayed notify completion if a wakeup was skipped.

## `sources/mold/third-party/tbb/src/tbb/misc.cpp`
- Purpose: low-frequency runtime utilities: page size, version printing, CPU feature detection, and static data definitions.
- Important symbols: `governor::cpu_features`, `concurrent_monitor_mutex::my_init_mutex`, `DefaultSystemPageSize`, `PrintVersion`, `PrintExtraVersionInfo`, `detect_cpu_features`, `check_cpuid`.
- Dependencies: `_exception.h`, `_machine.h`, `version.h`, `misc.h`, `governor.h`, `assert_impl.h`, `concurrent_monitor_mutex.h`.
- Integration role: shared utility backend for initialization diagnostics and architecture-feature gating.
- Risks: CPUID assembly paths are compiler/ABI-sensitive; version printing is gated by a global `PrintVersionFlag`, so extra version info is suppressed unless version output was requested first.

## `sources/mold/third-party/tbb/src/tbb/misc.h`
- Purpose: broad internal utility header for warnings, hardware/page sizing, affinity helpers, random generation, atomics, CPU features, and RTM helpers.
- Important symbols: `AvailableHwConcurrency`, `DefaultSystemPageSize`, `PrintVersion`, `FastRandom`, `atomic_update`, `affinity_helper`, `cpu_features_type`, transaction helpers like `begin_transaction`.
- Dependencies: `_config.h`, `_assert.h`, `_utils.h`, optional `oneapi/tbb/info.h`, OS affinity headers.
- Integration role: common support layer used across scheduler, market, binding, and speculative-locking code.
- Risks: mixes many unrelated facilities; affinity APIs are heavily platform-conditional and may silently noop on unsupported systems.

## `sources/mold/third-party/tbb/src/tbb/misc_ex.cpp`
- Purpose: OS-specific implementation of hardware concurrency and affinity-related helpers, including dynamic linking to external APIs.
- Important symbols: `AvailableHwConcurrency`, `destroy_process_mask`, `affinity_helper`, Windows processor-group helpers (`NumberOfProcessorGroups`, `FindProcessorGroupIndex`, `MoveThreadIntoProcessorGroup`).
- Dependencies: `misc.h`, `dynamic_link.h`, platform syscalls/APIs, and optionally libiomp symbol `kmp_set_thread_affinity_mask_initial`.
- Integration role: supplies the real runtime view of usable CPUs, honoring process affinity masks and processor groups.
- Risks: behavior is platform-complex and path-dependent; Linux/Unix mask sizing loops can fall back after syscall failures; Windows group math and `calculate_numa` heuristics are nontrivial and sensitive to large systems.

## `sources/mold/third-party/tbb/src/tbb/observer_proxy.cpp`
- Purpose: implementation of task-scheduler observer registration, lifetime management, and callback delivery.
- Important symbols: `observer_proxy`, `observer_list::{clear, insert, remove, remove_ref, do_notify_entry_observers, do_notify_exit_observers}`, exported `observe`.
- Dependencies: `observer_proxy.h`, `arena.h`, `main.h`, `thread_data.h`, atomics.
- Integration role: decouples observer object lifetime from scheduler traversal by wrapping observers in reference-counted proxies attached to arena-local lists.
- Concurrency model: list operations use `spin_rw_mutex`; callback delivery increments both proxy refs and observer busy counts, then releases locks before calling user code.
- Risks: lifetime protocol is intricate; `observe(false)` spins until `my_busy_count` reaches zero; comments acknowledge races with list cleanup and arena destruction that are handled manually.

## `sources/mold/third-party/tbb/src/tbb/observer_proxy.h`
- Purpose: declarations for observer proxy/list structures used by scheduler-observer support.
- Important symbols: `observer_list`, `observer_proxy`, `notify_entry_observers`, `notify_exit_observers`, `remove_ref_fast`.
- Dependencies: `_config.h`, `_aligned_space.h`, public `task_scheduler_observer.h`, `spin_rw_mutex.h`.
- Integration role: defines the reader/writer-locked intrusive list model that `observer_proxy.cpp` implements.
- Risks: `observer_proxy::my_prev` comment says head points to last item, but implementation uses `nullptr` for head predecessor; readers should trust code paths over comments here.

## `sources/mold/third-party/tbb/src/tbb/parallel_pipeline.cpp`
- Purpose: implementation of `parallel_pipeline`, including token tracking, filter chaining, ordered/serial buffering, and stage task recycling.
- Important symbols: `pipeline`, `input_buffer`, `task_info`, `stage_task`, exported `parallel_pipeline`, `set_end_of_input`.
- Dependencies: public `parallel_pipeline.h`, `spin_mutex`, allocators, `itt_notify.h`, TLS, `_exception.h`, small-object allocator.
- Integration role: executes filter trees as linearized runtime pipelines with bounded in-flight tokens and serialized stages where required.
- Behavior: first filter spawns or recycles `stage_task`s; serial filters use `input_buffer` to delay out-of-order tokens; parallel nullable-input filters use TLS to mark per-thread end-of-input.
- Risks: ownership is subtle because `stage_task` inherits `task_info` and may recycle itself; `input_buffer` grows dynamically and relies on token arithmetic modulo power-of-two array size; nullable-object semantics are easy to misread.

## `sources/mold/third-party/tbb/src/tbb/permit_manager.h`
- Purpose: abstract interface for worker-permit allocation and thread-request observation.
- Important symbols: `permit_manager`, `create_client`, `register_client`, `unregister_and_destroy_client`, `set_active_num_workers`, `adjust_demand`, `set_thread_request_observer`.
- Dependencies: `oneapi/tbb/info.h`, `_utils.h`, `thread_request_serializer.h`.
- Integration role: decouples arena demand accounting from the concrete market/private implementation that manages worker supply.
- Risks: `notify_thread_request` asserts that an observer was registered first; interface assumes implementations handle all synchronization.

## `sources/mold/third-party/tbb/src/tbb/pm_client.h`
- Purpose: base class for market/permit-manager clients, wrapping an `arena` and its worker demand.
- Important symbols: `pm_client`, `priority_level`, `set_top_priority`, `update_request`, `register_thread`, `unregister_thread`.
- Dependencies: `arena.h`.
- Integration role: adapter between permit-management logic and arena-specific request/allotment behavior.
- Risks: cached `my_min_workers`/`my_max_workers` must stay in sync with `arena::update_request`; only derived classes perform actual thread registration hooks.

## `sources/mold/third-party/tbb/src/tbb/private_server.cpp`
- Purpose: fallback/private RML server implementation that launches and manages worker threads without an external RML server.
- Important symbols: `private_server`, `private_worker`, `wake_some`, `try_insert_in_asleep_list`, `adjust_job_count_estimate`, `make_private_server`.
- Dependencies: cache-aligned allocator, `oneapi/tbb/mutex.h`, `rml_tbb.h`, `rml_thread_monitor.h`, `scheduler_common.h`, `governor.h`, `misc.h`.
- Integration role: used when shared RML factory creation fails or private RML is selected; supplies worker lifecycle, sleeping, wakeups, and shutdown.
- Concurrency model: `my_slack` tracks spare/needed worker capacity; sleeping workers sit on `my_asleep_list_root`; wakeups may launch new threads or notify sleeping ones.
- Risks: state machine (`st_init`/`st_starting`/`st_normal`/`st_quit`) is subtle, especially around startup/shutdown races and handle ownership; wake logic intentionally separates slack accounting from sleep-list mutation.
