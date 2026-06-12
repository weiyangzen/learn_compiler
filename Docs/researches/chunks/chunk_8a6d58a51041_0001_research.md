# Chunk Research: chunk_8a6d58a51041_0001

Source: `sources/llvm-project/openmp/runtime/src/kmp_runtime.cpp`
Line range: 1-7066

## Scope Summary

This chunk covers the first 7066 lines of `kmp_runtime.cpp`, including early includes and globals, global thread-id discovery, warnings/abort/storage-map diagnostics, ordered and single-region support, the main parallel fork/join paths, serialized parallel handling, team/thread/root allocation and reuse, worker-thread launch, runtime shutdown, duplicate library registration, MIC/mwait probing, and the opening of serial runtime initialization.

The chunk is the core lifecycle implementation for OpenMP runtime execution up to, but not including, the full body of `__kmp_do_serial_initialize()` and later APIs in the same file. Later chunks must be consulted for middle/parallel initialization, hidden-helper initialization, task invocation wrappers, public push APIs, internal fork/join barrier implementations, cleanup internals, affinity display helpers, pause/resume, distributed barrier resize helpers, and target initialization.

## APIs And Entry Points

### Thread identity and registration

- `__kmp_get_global_thread_id()` finds the current runtime global thread id. It prefers thread-local mechanisms (`KMP_TDATA_GTID`, keyed TLS) when enabled, otherwise scans `__kmp_threads` by comparing the current stack address against each thread's recorded stack bounds. It refines stack bounds for root threads when the stack grows. The function explicitly documents a known unsynchronized access risk while scanning `__kmp_threads`.
- `__kmp_get_global_thread_id_reg()` returns a valid gtid, registering a new root thread under `__kmp_initz_lock` if the caller has no gtid. It can perform serial initialization via `__kmp_do_serial_initialize()` or register a sibling root via `__kmp_register_root(FALSE)`.
- `__kmp_register_root(int initial_thread)` creates or reuses the root data hierarchy for a root thread, assigns a gtid, updates `__kmp_all_nth`, `__kmp_nth`, gtid mode, root/hot/serial teams, TLS, affinity state, contention group root, OMPT/OMPD notifications, and creates the root worker representation.
- `__kmp_unregister_root_current_thread(int gtid)` and Windows-only `__kmp_unregister_root_other_thread(int gtid)` remove inactive root threads, waiting for proxy or hidden-helper tasks before resetting root state.

### Parallel, serialized parallel, and teams control

- `__kmp_fork_call(...)` is the main parallel-region fork entry. It decides whether execution is serialized, a regular parallel region, a teams construct, or a parallel nested inside teams. It computes thread count from `num_threads`, ICVs, task thread limits, dynamic adjustment, active-level limits, and library mode. It allocates a team, copies/overrides ICVs, handles proc-bind, hot teams, OMPT events, ITT frames, affinity setup, internal fork barrier, and primary-thread microtask invocation.
- `__kmp_join_call(...)` is the matching join entry. It handles serialized regions, regular parallel joins, teams-exit special cases, OMPT/ITT events, affinity restoration, task state restoration, root active/in-parallel accounting, freeing/reusing teams, and restoring the parent team onto the primary thread.
- `__kmp_serialized_parallel(ident_t *loc, kmp_int32 global_tid)` enters a serialized parallel region. It uses the calling thread's cached serial team or allocates a new serial team for nested serialized use, pushes a new implicit task, copies ICVs from the parent, applies nested nthreads and proc-bind ICVs, manages dispatch/task-team stacks, display affinity, cancel state, and OMPT callbacks.
- `__kmp_serial_fork_call(...)` executes serialized fork work for Intel and GNU call contexts. Intel mode invokes the microtask directly, with special handling for teams master and for parent-team argv reuse when `ap == NULL`. GNU mode returns to caller after setting up lightweight OMPT task-team state.
- `__kmp_fork_in_teams(...)` handles a parallel region closely nested inside a teams construct. It can execute serialized nested work directly, or update the already-created hot parent team, adjust team size for `num_threads`, update teams metadata, partition places, perform an internal fork, and invoke the primary microtask.
- `__kmp_is_fork_in_teams()` and `__kmp_is_entering_teams()` encode teams-related fork classification.
- `__kmp_parallel_deo()` and `__kmp_parallel_dxo()` implement ordered parallel-region enter/exit bookkeeping. With `BUILD_PARALLEL_ORDERED`, they wait on and update `team->t.t_ordered.dt.t_value`; with consistency checks they push/pop ordered synchronization state.
- `__kmp_enter_single()` and `__kmp_exit_single()` implement `single` construct arbitration via `team->t.t_construct` and the thread-local `this_construct`, with optional consistency checking and ITT instrumentation.

### ICV and query APIs in this chunk

- `__kmp_save_internal_controls()` pushes an ICV snapshot onto a serialized team's control stack when nested serialized levels require per-level restoration.
- `__kmp_set_num_threads()` clamps and stores `nproc`, and may shrink the root hot team immediately when the runtime is initialized, the root is inactive, hot teams are enabled, and hot-team mode allows releasing extra threads.
- `__kmp_set_max_active_levels()` validates and stores `max_active_levels`.
- `__kmp_get_max_active_levels()` returns the current task ICV value.
- `__kmp_set_num_teams()`, `__kmp_get_max_teams()`, `__kmp_set_teams_thread_limit()`, and `__kmp_get_teams_thread_limit()` manipulate global per-device teams ICVs.
- `__kmp_set_schedule()` validates public schedule kind/chunk, maps public `kmp_sched_t` values to internal `sched_type`, applies modifiers, and stores the current task schedule ICV.
- `__kmp_get_schedule()` maps the internal schedule ICV back to public kind and chunk.
- `__kmp_get_ancestor_thread_num()` and `__kmp_get_team_size()` answer nesting queries, including special adjustment for teams constructs where multiple nested teams share an apparent level.
- `__kmp_get_schedule_global()` synthesizes a runtime schedule from global schedule kind, chunk, static flavor, guided flavor, and modifiers.

### Team, thread, and root lifecycle

- `__kmp_reserve_threads()` computes the usable thread count for a fork while `__kmp_forkjoin_lock` is held. It applies dynamic adjustment, `KMP_ALL_THREADS`/device thread limit, `OMP_THREAD_LIMIT` via contention-group accounting, hidden-helper reserved slots, array-capacity expansion, warnings, and strict `num_threads` errors.
- `__kmp_fork_team_threads()` installs the primary thread and workers into a team, optionally using an existing hot team. It initializes per-thread team cache fields, barrier states, teams metadata, distributed barriers, task state, and display-affinity flags.
- `__kmp_allocate_team()` is the main team allocator/reuser. It prefers hot teams when appropriate, then team pool entries, then fresh allocation. It handles hot-team same-size reuse, shrink, growth, reserved workers, team-array reallocation, barrier resizing, place partitioning, OMPT ids, task-team slots, argv allocation, and initial barrier state.
- `__kmp_free_team()` returns non-hot teams to the team pool after waiting for reap-safe workers, releasing task teams, freeing nested nthreads overrides, freeing worker threads, and handling distributed barrier removal. For hot teams it keeps the structure and may pop contention-group roots from worker threads created for teams constructs.
- `__kmp_reap_team()` destroys a pooled team's arrays, argv storage, and team object.
- `__kmp_allocate_thread()` gets a worker from `__kmp_thread_pool` or creates a new OS worker. It initializes monitor thread creation if required, assigns a gtid (respecting hidden-helper slots), allocates a reserve serial team, initializes thread state, random state, barrier flags, affinity state, counters, TLS mode, and calls `__kmp_create_worker()`.
- `__kmp_free_thread()` does not destroy the worker; it clears team/root/dispatch associations, switches barrier flags to thread-local waiting, releases contention-group state, frees implicit task state, inserts the thread into the sorted thread pool by gtid, updates pool-active accounting, and decrements `__kmp_nth`.
- `__kmp_reap_thread()` terminates and destroys a worker/root thread object. For non-root workers it releases the fork barrier, calls `__kmp_reap_worker()`, then frees implicit tasks, fast memory, suspend state, consistency stack, private common table, bget data, affinity mask, hierarchical scheduling data, serial team, and the `kmp_info_t`.
- `__kmp_expand_threads()` grows `__kmp_threads` and `__kmp_root`, preserving old arrays in `__kmp_old_threads_list` for readers and resizing the threadprivate cache when needed.
- `__kmp_initialize_root()` allocates and initializes a root team and initial hot team for a root hierarchy.
- `__kmp_initialize_info()` initializes a `kmp_info_t` for membership in a given team: team cache, tid, reap state, root pointer, implicit task, dispatch buffer, private common table, contention group, and dispatch indexes.
- `__kmp_initialize_team()` and `__kmp_reinitialize_team()` set team-level fields and implicit-task ICVs for new or reused teams.
- `__kmp_allocate_team_arrays()`, `__kmp_free_team_arrays()`, and `__kmp_reallocate_team_arrays()` manage arrays for team threads, shared dispatch buffers, per-thread dispatch, and implicit-task taskdata.
- `__kmp_alloc_argv_entries()` manages inline versus page-allocated argv storage for microtask arguments.
- `__kmp_free_hot_teams()` and `__kmp_reset_root()` recursively free hot-team trees and root hierarchy state on root unregister.

### Worker loop and shutdown

- `__kmp_launch_thread(kmp_info_t *this_thr)` is the worker OS-thread body. It initializes profiling/OMPT/OMPD/consistency state, waits at `__kmp_fork_barrier()`, runs assigned team microtasks through `team->t.t_invoke(gtid)`, joins through `__kmp_join_barrier()`, exits when `g_done` is set, runs threadprivate destructors, finalizes profiling, and returns its thread object.
- `__kmp_internal_end_dest()` is a TLS destructor adapter that decodes stored `gtid + 1` and calls `__kmp_internal_end_thread()`.
- `__kmp_internal_end_dtor()` is a Unix dynamic-library destructor that calls the atexit shutdown path.
- `__kmp_internal_end_atexit()` calls `__kmp_internal_end_library(-1)` and closes the Windows console.
- `__kmp_internal_end()` unregisters this runtime instance, marks `g_done`, reaps monitor/workers/teams/task teams as appropriate, waits for Unix blocking workers, clears `__kmp_init_common` and `__kmp_init_gtid`, calls `__kmp_cleanup()`, and finalizes OMPT.
- `__kmp_internal_end_library(int gtid_req)` performs full-library shutdown, including hidden-helper team deinit, root unregister for the calling root, worker early return, locking on `__kmp_initz_lock` and `__kmp_forkjoin_lock`, `__kmp_internal_end()`, allocator finalization, and Windows console cleanup.
- `__kmp_internal_end_thread(int gtid_req)` handles thread-exit cleanup. It may unregister a root, skip dynamic-library global shutdown unless hard-paused, and only calls `__kmp_internal_end()` when no root siblings remain.
- `__kmp_itthash_clean()` frees ITT region/barrier domain hash entries during shutdown.

### Diagnostics, registration, and platform helpers

- `__kmp_check_stack_overlap()`, `__kmp_print_storage_map_gtid()`, `__kmp_print_thread_storage_map()`, and `__kmp_print_team_storage_map()` implement storage-map diagnostics and stack-overlap validation.
- `__kmp_warn()`, `__kmp_abort_process()`, `__kmp_abort_thread()`, and `__kmp_infinite_loop()` implement warning and abort behavior.
- Windows `DllMain()` calls library/thread cleanup on detach when safe.
- `__kmp_get_random()` and `__kmp_init_random()` implement the per-thread linear congruential random generator used by dynamic random thread adjustment.
- Debug-only `__kmp_print_structure()` and helpers dump global thread/root/team/pool relationships.
- `__kmp_register_library_startup()` detects duplicate OpenMP runtime copies using an environment variable, shared memory, or `/tmp` file depending on platform support. It checks whether a neighboring runtime is alive by parsing an encoded flag address/value, honors `KMP_DUPLICATE_LIB_OK`, and removes dead registrations.
- `__kmp_unregister_library()` removes the registration if it belongs to this runtime instance.
- MIC and mwait helpers in this chunk include `__kmp_check_mic_type()` and `__kmp_user_level_mwait_init()`, plus a weak fallback `getauxval()` when needed.
- `__kmp_do_serial_initialize()` begins at line 7053 but this chunk only includes its assertions and `ompt_pre_init()` call through line 7066.

## Control Flow

### Normal first-use path

If a thread enters the runtime without a gtid, `__kmp_get_global_thread_id_reg()` obtains `__kmp_initz_lock` and either performs serial initialization or calls `__kmp_register_root(FALSE)`. Root registration obtains `__kmp_forkjoin_lock`, ensures global arrays have capacity, picks a gtid slot, updates global counters and gtid mode, initializes root/hot/serial teams, installs the root thread into `__kmp_threads`, sets TLS, creates worker state for the root, initializes barrier and affinity bookkeeping, creates a contention-group root, sends tool callbacks, and releases the forkjoin lock.

The actual serial initialization body is outside this chunk after line 7066, but this chunk shows the bootstrap functions it depends on and the start of `__kmp_do_serial_initialize()`.

### Regular parallel fork and join

`__kmp_fork_call()` initializes parallel runtime state if needed, reads the caller's current team/root/task ICVs, emits OMPT parallel-begin callbacks, and classifies teams-related cases. For non-serialized execution it acquires `__kmp_forkjoin_lock` while reserving threads and allocating a team. It sets team parent, master tid, current construct count, microtask, invoker, level/active-level, schedule, cancellation state, allocator, nested-nthreads state, floating-point control, argv, root active state, and worker memberships. It then releases the forkjoin lock after `__kmp_fork_team_threads()` and ICV-copy setup. If not a teams outer fork, `__kmp_internal_fork()` wakes workers. The primary thread invokes `team->t.t_invoke(gtid)`.

`__kmp_join_call()` reverses the process. It performs the internal join barrier unless exiting an internal teams path, sends tool callbacks, restores affinity partitions, handles the special hot-team-preserving path for parallel regions inside teams, otherwise locks `__kmp_forkjoin_lock`, decrements root parallel accounting, ends implicit tasks, restores the parent task/team state, frees or parks the team, restores primary-thread cache fields, and returns control to serial execution.

### Serialized parallel path

When thread limits, nesting limits, serial-library mode, or dynamic adjustment reduce execution to one thread, `__kmp_fork_call()` calls `__kmp_serial_fork_call()`, which calls `__kmpc_serialized_parallel()`. The serialized team becomes the current team, nested serialization level is incremented, a new implicit task and dispatch stack frame are set up, ICVs are copied and adjusted, and OMPT events are emitted. Intel call context directly invokes the microtask. GNU call context returns to caller with lightweight OMPT state linked. `__kmp_join_call()` detects `team->t.t_serialized` and delegates exit to `__kmpc_end_serialized_parallel()` with teams-level adjustments.

### Team and thread reuse

Team allocation prefers hot teams when the root is inactive or when a suitable nested hot team exists. Hot-team reuse is optimized to avoid unnecessary writes; same-size reuse mostly reinitializes task/ICV state, shrink paths either free extra threads or park them depending on hot-team mode, and grow paths revive reserved threads, reallocate arrays, or allocate new workers. Non-hot teams are pulled from `__kmp_team_pool` if large enough; undersized pooled teams are reaped. Fresh teams allocate all team arrays and argv storage.

Worker allocation prefers `__kmp_thread_pool`, removing a sorted-by-gtid entry, clearing pool-active state, and reinitializing it for the target team. If no worker is available, a new `kmp_info_t` is allocated, assigned a gtid, given a reserve serial team, initialized, added to counters, assigned affinity state, and created as an OS worker.

Worker freeing clears runtime associations and inserts the thread into the sorted pool. Reaping is deferred until shutdown or root reset.

### Shutdown flow

Shutdown has separate thread-exit and library-exit APIs. Both protect global teardown with `__kmp_initz_lock` and `__kmp_forkjoin_lock` after early checks. Hidden-helper team shutdown is requested before broader teardown when initialized. Root threads unregister themselves if inactive; active root shutdown sets abort/done and returns. Worker threads generally just clear task-team state and return. Full teardown unregisters the duplicate-library marker, sets `g_done`, reaps worker pool and team pool when no active roots remain, reaps monitor as needed, waits for Unix blocking workers, clears init flags, calls cleanup, and finalizes OMPT.

## State And Data Structures

Major global state touched in this chunk:

- `__kmp_threads`, `__kmp_root`, `__kmp_threads_capacity`, `__kmp_old_threads_list`: global thread/root registries and capacity-management state.
- `__kmp_nth`, `__kmp_all_nth`, `__kmp_max_nth`, `__kmp_sys_max_nth`, `__kmp_avail_proc`: live/allocated/capacity accounting.
- `__kmp_thread_pool`, `__kmp_thread_pool_insert_pt`, `__kmp_thread_pool_active_nth`: sorted worker reuse pool and active-pool accounting.
- `__kmp_team_pool`: reusable non-hot team pool.
- `__kmp_global.g.g_done`, `__kmp_global.g.g_abort`, `__kmp_global.g.g_dynamic_mode`: shutdown and dynamic-thread policy.
- `__kmp_init_serial`, `__kmp_init_parallel`, `__kmp_init_gtid`, `__kmp_init_common`, `__kmp_init_monitor`, hidden-helper init flags: runtime initialization flags.
- `__kmp_forkjoin_lock`, `__kmp_initz_lock`, `__kmp_monitor_lock`, `__kmp_tp_cached_lock`, `__kmp_stdio_lock`, `__kmp_exit_lock`: bootstrap locks protecting critical lifecycle paths.
- `__kmp_nested_nth`, `__kmp_nested_proc_bind`, `__kmp_sched`, `__kmp_chunk`, `__kmp_static`, `__kmp_guided`, `__kmp_nteams`, `__kmp_teams_thread_limit`: ICV and schedule globals.
- Hot-team settings `__kmp_hot_teams_max_level` and `__kmp_hot_teams_mode`.
- Affinity globals under `KMP_AFFINITY_SUPPORTED`, including `__kmp_affinity`, display-affinity flags, and place partitions.
- Tooling/profiling state for OMPT, OMPD, ITT, and LLVM time tracing.
- Duplicate-library registration globals `__kmp_registration_flag`, `__kmp_registration_str`, and, when shared-memory registration is enabled, `__kmp_shm_available`, `__kmp_tmp_available`, and `temp_reg_status_file_name`.

Major object fields manipulated:

- `kmp_info_t::th`: team/root pointers, current task, serial team, dispatch pointer, local construct counter, task state, reap state, pool links, suspend/sleep state, barrier slots, hot-team array, teams metadata, place partition, default allocator, contention-group root, random generator, consistency stack, private common table.
- `kmp_team_t::t`: thread arrays, dispatch arrays, implicit-task data, argv, parent, level/active level, serialized count, nproc/max_nproc, microtask/invoker, master metadata, task-team pointers, nested nthreads pointer, proc-bind, schedule, cancel state, barrier state, distributed barrier pointer, hot-team size-changed flag, default allocator, OMPT info.
- `kmp_root_t::r`: root team, hot team, root thread, active flag, in-parallel count, begin lock/state, blocktime, affinity assignment flag.
- `kmp_cg_root_t`: contention-group root, thread limit, nthreads, parent group link.

## Dependencies

Headers included at the top provide most types and helpers: `kmp.h`, affinity, atomics, environment, errors/i18n/io, ITT, settings, stats, string helpers, wait/release, dispatch, utils, optional hierarchical dispatch, OMPT, OMPD, and LLVM time profiler.

Important external or later-defined functions/macros visible in this chunk include:

- Initialization and cleanup: `__kmp_parallel_initialize()`, `__kmp_serial_initialize()` indirectly, `__kmp_cleanup()`, `ompt_pre_init()`, `ompt_fini()`, `__kmp_init_memkind()`, `__kmp_init_target_mem()`, `__kmp_fini_*`, `__kmp_init_target_task()`.
- Thread and OS operations: `__kmp_create_worker()`, `__kmp_reap_worker()`, `__kmp_create_monitor()`, `__kmp_reap_monitor()`, `__kmp_still_running()`, `__kmp_is_thread_alive()`, `__kmp_free_handle()`, TLS get/set helpers.
- Barrier and synchronization: `__kmp_fork_barrier()`, `__kmp_join_barrier()`, `__kmp_internal_fork()`, `__kmp_internal_join()`, `__kmp_resize_dist_barrier()`, `__kmp_add_threads_to_team()`, `distributedBarrier`.
- Tasking: `__kmp_init_implicit_task()`, `__kmp_push_current_task_to_thread()`, `__kmp_pop_current_task_from_thread()`, `__kmp_free_implicit_task()`, `__kmp_push_task_team_node()`, `__kmp_free_task_team()`, `__kmp_reap_task_teams()`, `__kmp_wait_to_unref_task_teams()`, `__kmp_task_team_wait()`.
- ICV helpers: `copy_icvs()`, `set__nproc()`, `get__nproc_2()`, `get__dynamic_2()`, `set__max_active_levels()`, `get__sched_2()`, schedule modifier helpers and mapping table.
- Affinity and topology: `__kmp_assign_root_init_mask()`, `__kmp_reset_root_init_mask()`, `__kmp_affinity_set_init_mask()`, `__kmp_aux_display_affinity()`, `kmp_affinity_raii_t`.
- Tooling: many OMPT callback helpers, OMPD breakpoints, ITT frame/metadata/stack helpers, stats macros.
- Environment/registration: `__kmp_env_get/set/unset`, `__kmp_detect_shm()`, `__kmp_detect_tmp()`, `__kmp_is_address_mapped()`, shared-memory and POSIX file APIs under `KMP_USE_SHM`.

## Risks And Edge Cases

- `__kmp_get_global_thread_id()` explicitly contains an unsynchronized scan over `__kmp_threads`; comments describe a use-after-free style race if a thread unregisters while another thread scans.
- `__kmp_fork_call()` comments note potentially unsafe assumptions around `__kmp_init_serial` and `__kmp_threads` not being synchronized with shutdown.
- Many lifecycle functions rely on strict lock ordering: registration and shutdown use `__kmp_initz_lock` and `__kmp_forkjoin_lock`; comments warn that unregister paths should not be called while holding conflicting locks.
- `__kmp_expand_threads()` relies on callers holding `__kmp_forkjoin_lock` and keeps old thread arrays alive to avoid invalidating concurrent readers. Cleanup of old arrays is outside this chunk.
- Capacity accounting must subtract reserved hidden-helper slots except while initializing hidden-helper threads. Incorrect accounting could overlap helper and regular gtid slots.
- Hot-team handling has complex level arithmetic for teams constructs. Several paths intentionally avoid changing apparent nesting levels or preserve hot teams for reuse; cross-path consistency depends on matching fork/join teams logic.
- Distributed-barrier paths require `th_used_in_team` state transitions and explicit wakeups. Incorrect ordering can leave workers waiting on old barrier locations.
- Tasking cleanup waits for `KMP_SAFE_TO_REAP`, may resume sleeping threads, and has Windows-specific dead-thread handling. A worker stuck in tasking can stall team free.
- `__kmp_free_thread()` frees implicit task state before pooling because implicit task data can be shared in some hot-team-disabled cases. Future changes around implicit task ownership must preserve this invariant.
- `__kmp_reap_thread()` notes a timing hole around `th_active_in_pool` and `__kmp_thread_pool_active_nth` if a worker is killed while waking; comments treat this as harmless during unload.
- Duplicate-library detection dereferences an address parsed from another registration after checking it is mapped. This remains inherently platform-sensitive and depends on `__kmp_is_address_mapped()`.
- Shared-memory registration uses fixed `SHM_SIZE` and falls back to `/tmp` or env vars. `/tmp` selection ignores `TMPDIR` by TODO, and failure modes rely on warning plus fallback.
- `__kmp_unregister_library()` frees `temp_reg_status_file_name` but does not set it to null in this chunk; repeated unregister attempts are guarded by registration state but could be fragile if called out of expected order.
- Serialized parallel regions allocate nested dispatch buffers and sometimes new serial teams. Comments acknowledge resource exhaustion concerns and questions about ICV behavior for nested serialized teams.
- FP control propagation only exists on x86/x86_64. Other architectures use no-op macros.
- `__kmp_launch_thread()` has a consistency-stack allocation comment marked as possible memory leak; the matching free is in `__kmp_reap_thread()` if consistency checking is enabled.
- `__kmp_do_serial_initialize()` begins at the chunk boundary; initialization side effects after `ompt_pre_init()` are not visible here.

## Unresolved Cross-Chunk References

- Full serial initialization: `__kmp_do_serial_initialize()` starts at lines 7053-7066 and continues beyond this chunk. Its allocation of global arrays, settings parsing, library registration startup invocation, and initial root registration must be researched in the next chunk.
- Middle and parallel initialization: `__kmp_parallel_initialize()`, `__kmp_middle_initialize()`, hidden-helper initialization, and target initialization are declared or called here but defined later.
- Internal barriers: `__kmp_internal_fork()`, `__kmp_internal_join()`, `__kmp_fork_barrier()`, and `__kmp_join_barrier()` are central to worker wake/join behavior but are only referenced in this chunk.
- Serialized parallel exit: `__kmpc_end_serialized_parallel()` is called but not defined here; it must restore serialized-team state, dispatch stack, task-team stack, and ICV stack created in this chunk.
- Tasking internals: task-team wait/free/reap, implicit task initialization/free, current-task push/pop, and proxy or hidden-helper task handling are cross-file or later-chunk dependencies.
- Cleanup internals: `__kmp_cleanup()` is declared and called but implemented later; it likely frees global arrays, old thread lists, settings, locks, and other state touched here.
- Affinity display and reset helpers, distributed-barrier resizing helpers, pause/resume helpers, and target-task initialization are only referenced here and need later chunks for complete behavior.
- OMPT/OMPD and ITT helpers are mostly external or included through support-specific headers; event ordering is visible here but callback data structure details are not.
