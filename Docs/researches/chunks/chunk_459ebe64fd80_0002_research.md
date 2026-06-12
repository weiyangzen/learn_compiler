# Chunk Research: chunk_459ebe64fd80_0002

Source path: `sources/llvm-project/openmp/runtime/src/kmp_runtime.cpp`
Line range: 7067-9388

## Scope

This chunk is the closing slice of `kmp_runtime.cpp`. It starts inside `__kmp_do_serial_initialize()` after earlier OMPT pre-initialization and covers the rest of the file through staged runtime initialization, invoked-task entry/exit, teams-region support, fork/join barriers, optional load balancing, shutdown cleanup, user-facing runtime control helpers, affinity-format capture, blocktime/default settings, reduction-method selection, pause/resume, distributed-barrier resizing, hidden-helper thread initialization, nesting-mode setup, libomptarget callback lookup, and disabled-feature export stubs.

The range is executable runtime code, not a standalone compilation unit. It depends heavily on file-scope declarations and initialization prologue code from earlier chunks, plus OpenMP runtime data structures and platform feature macros from surrounding headers.

## APIs And Data Defined

- Initialization APIs:
  - `__kmp_serial_initialize()` wraps `__kmp_do_serial_initialize()` with `__kmp_initz_lock`.
  - `__kmp_middle_initialize()` wraps `__kmp_do_middle_initialize()` with the same bootstrap lock.
  - `__kmp_parallel_initialize()` performs parallel-stage setup after serial/middle initialization.
  - `__kmp_hidden_helper_initialize()` initializes hidden-helper affinity, counters, and helper teams after parallel initialization.
  - The visible tail of `__kmp_do_serial_initialize()` initializes locks, allocator, runtime configuration defaults, barriers, environment, thread/root arrays, root thread registration, atfork/atexit/signal hooks, version/environment output, and OMPT post-init.
  - `__kmp_do_middle_initialize()` finalizes affinity/topology-derived defaults, default team size, nesting-mode thread counts, blocktime adjustment, and `__kmp_init_middle`.

- Task invocation and teams APIs:
  - `__kmp_run_before_invoked_task()` resets per-thread construct and dispatch state and pushes consistency-check parallel state.
  - `__kmp_run_after_invoked_task()` pops consistency state and finishes the implicit task.
  - `__kmp_invoke_task_func()` runs a regular team microtask with ITT, OMPT, SSC, and stats instrumentation.
  - `__kmp_teams_master()` creates a contention-group root for a teams primary thread, forks the league's wrapped microtask, adjusts recorded team size, and joins without a worker join barrier.
  - `__kmp_invoke_teams_master()` is the invoked-task wrapper for the outer teams league and marks OMPT parallel flags as `ompt_parallel_league`.

- Runtime ICV/control APIs:
  - `__kmp_push_num_threads()` and `__kmp_push_num_threads_list()` record requested `num_threads` values on the current thread.
  - `__kmp_set_strict_num_threads()` records strict `num_threads` diagnostics metadata.
  - `__kmp_push_num_teams()` and `__kmp_push_num_teams_51()` compute and store requested teams/threads limits for OpenMP 5.0 and 5.1 style bounds.
  - `__kmp_push_proc_bind()` records the next `proc_bind` setting.
  - `__kmp_user_set_library()` and `__kmp_aux_set_library()` set serial/turnaround/throughput library behavior.
  - `__kmp_aux_set_stacksize()` sets the default worker stack size before parallel initialization.
  - `__kmp_aux_set_blocktime()` normalizes and stores blocktime and monitor intervals in the current and serial teams.
  - `__kmp_aux_set_defaults()` re-runs environment parsing from a caller-provided string.
  - `__kmp_omp_display_env()` initializes as needed and prints the OpenMP environment.

- Fork/join and load-balancing APIs:
  - `__kmp_internal_fork()` resets team construct/ordered/dispatch state and releases workers through the fork barrier.
  - `__kmp_internal_join()` waits at the join barrier and emits OMPT barrier/implicit-task end callbacks.
  - Under `USE_LOAD_BALANCE`, `__kmp_active_hot_team_nproc()` counts active hot-team workers and `__kmp_load_balance_nproc()` computes a dynamic team size from system load, hot-team activity, and pool activity.

- Cleanup and begin/end helpers:
  - `__kmp_cleanup()` tears down parallel, middle, and serial runtime state, frees thread/root arrays, old thread-array copies, locks, OMPD environment memory, affinity strings, nesting arrays, stats, and the default allocator.
  - `__kmp_ignore_mppbeg()` and `__kmp_ignore_mppend()` read legacy environment variables that can make `__kmpc_begin()`/`__kmpc_end()` non-no-op.
  - `__kmp_internal_begin()` registers/looks up the current root and sets `r_begin` under `r_begin_lock`.

- Team-query and affinity-format APIs:
  - Static `__kmp_aux_get_team_info()` resolves the teams team associated with the current thread, accounting for serialized nesting.
  - `__kmp_aux_get_team_num()` and `__kmp_aux_get_num_teams()` implement team-number queries with serialized-teams fallbacks.
  - `kmp_affinity_format_field_t` and `__kmp_affinity_format_table[]` define supported affinity-format fields.
  - `__kmp_aux_capture_affinity_field()` parses one `%` field, formats thread/team/process/host/affinity data, and advances the parser.
  - `__kmp_aux_capture_affinity()` formats a complete affinity string into a `kmp_str_buf_t`.
  - `__kmp_aux_display_affinity()` prints the captured string.

- Reduction and pause APIs:
  - `__kmp_determine_reduction_method()` selects critical, atomic, tree, or empty reduction paths based on team size, compiler-generated support, architecture/OS tuning, and `KMP_FORCE_REDUCTION`.
  - `__kmp_get_reduce_method()` exposes the current thread's packed reduction method for tests.
  - `__kmp_soft_pause()`, `__kmp_hard_pause()`, `__kmp_resume_if_soft_paused()`, and `__kmp_pause_resource()` implement pause-resource state transitions.

- Barrier resizing and hidden-helper APIs/data:
  - `__kmp_resize_dist_barrier()` removes workers from a distributed-barrier team, wakes sleeping workers as needed, updates the barrier thread count, and resets the release state.
  - `__kmp_add_threads_to_team()` marks workers for re-entry into the team and waits until they report `th_used_in_team == 1`.
  - Global hidden-helper state is defined: `__kmp_hidden_helper_threads`, `__kmp_hidden_helper_main_thread`, `__kmp_unexecuted_hidden_helper_tasks`, `__kmp_hidden_helper_threads_num`, and `__kmp_enable_hidden_helper`.
  - Anonymous-namespace `__kmp_hit_hidden_helper_threads_num` and `__kmp_hidden_helper_wrapper_fn()` synchronize hidden-helper thread startup.
  - `__kmp_hidden_helper_threads_initz_routine()` registers a hidden-helper root, records helper-thread pointers, launches a helper fork, clears initialization state, and releases deinitialization waiters.

- Nesting/libomptarget/export APIs:
  - `__kmp_init_nesting_mode()` allocates nesting-mode arrays and ensures `__kmp_nested_nth` capacity.
  - `__kmp_set_nesting_mode_threads()` derives nested team sizes from topology or a fallback heuristic and updates `nproc`/`max_active_levels`.
  - When `ENABLE_LIBOMPTARGET` is set, `kmp_target_sync_cb` and `__kmp_target_init()` dynamically resolve `__tgt_target_sync`.
  - Disabled-feature stubs export `__kmp_reset_stats()`, `__kmp_omp_debug_struct_info`, `__kmp_debugging`, `__kmp_itt_fini_ittlib()`, and `__kmp_itt_init_ittlib()` when corresponding features are off.

## Control Flow

Initialization is staged and lock-protected. Public wrappers first check the relevant flag, acquire `__kmp_initz_lock`, re-check, then call the internal initializer. Serial initialization creates global locks and arrays, registers the initial root, and marks `__kmp_init_serial`; middle initialization depends on serial state and computes topology/affinity-sensitive defaults before setting `__kmp_init_middle`; parallel initialization depends on middle state, rejects initialization while `g_done` is set, saves x86 floating-point control state where applicable, initializes suspend support, chooses the dynamic mode, and marks `__kmp_init_parallel`.

Hidden-helper initialization is deliberately sequenced after parallel initialization. It first calls `__kmp_parallel_initialize()` without holding `__kmp_initz_lock`, then acquires the lock for the hidden-helper double-check to avoid deadlock. The platform-independent helper-thread setup is delegated to `__kmp_do_initialize_hidden_helper_threads()`, with synchronization through hidden-helper wait/release functions outside this chunk.

The regular invoked-task path is: reset dispatch/construct state, enter optional ITT/OMPT/stats instrumentation, call `__kmp_invoke_microtask()` using the team's stored microtask pointer and argument vector, clear OMPT exit-frame state, leave instrumentation, then finish the implicit task. The teams variant wraps `__kmp_teams_master()`, which creates a new contention-group root and launches the wrapped teams microtask using `__kmp_fork_call()`.

The fork path resets team-level construct, ordered, and dispatch-buffer state, validates team membership in debug builds, and releases workers through `__kmp_fork_barrier()`. The join path waits through `__kmp_join_barrier()` and then emits OMPT sync-region and implicit-task-end callbacks depending on the waiting state and whether the parallel region represents teams or a normal implicit parallel barrier.

Teams sizing flows through `__kmp_push_num_teams()` or `__kmp_push_num_teams_51()`, then into static `__kmp_push_thread_limit()`. That helper initializes middle state if necessary, computes defaults from `__kmp_teams_thread_limit`, `__kmp_avail_proc`, `__kmp_dflt_team_nth`, task `thread_limit`, and `__kmp_teams_max_nth`, emits warnings for impossible user requests, and stores the effective per-team thread count in `th_teams_size.nth`.

Cleanup runs in reverse-stage order: remove signals and clear parallel state, uninitialize affinity/hierarchy and clear middle state, destroy the runtime and clear serial state, then free threadprivate caches, root/thread arrays, old thread arrays, lock tables, OMPD data, affinity/nesting allocations, hierarchical schedulers, stats, and allocator state. This function assumes its caller already holds the initialization lock.

Affinity formatting is a small parser loop. `__kmp_aux_capture_affinity()` iterates literals and `%` fields; each field parser handles `%%`, zero-padding, justification, up to eight width digits, short or `{long}` field names, then dispatches on canonical short name to collect current thread, team, host, process, native-thread, ancestor, teams, or affinity-mask data.

Reduction-method selection first uses the team size to choose `empty_reduce_block` for serialized teams. For larger teams it tests whether compiler-generated atomic and tree reductions are available, applies architecture/OS-specific heuristics, and finally lets `__kmp_force_reduction_method` override if the forced method is supported.

Pause-resource flow is state-machine based. Soft pause only sets `__kmp_pause_status`; hard pause sets the status and shuts down the runtime via `__kmp_internal_end_thread(-1)`. Soft resume wakes or prevents sleeping workers by checking fork-join barrier flags and suspend locks. The public `__kmp_pause_resource()` validates requested transitions and returns `0` on success or `1` on invalid/already-paused/already-resumed requests.

Distributed-barrier resizing uses `th_used_in_team` as a transition protocol. Removing threads waits for state `3` to become in-use state `1`, stores state `2`, releases the barrier, wakes sleepers until workers report state `0`, then changes the barrier's thread count. Adding threads compare-and-stores `0 -> 3`, wakes them, and spins until each reports state `1`.

## State And Data Effects

- Global runtime lifecycle flags mutated here include `__kmp_global.g.g_abort`, `__kmp_global.g.g_done`, `__kmp_init_serial`, `__kmp_init_middle`, `__kmp_init_parallel`, `__kmp_init_hidden_helper_threads`, `__kmp_init_hidden_helper`, `__kmp_init_counter`, and `__kmp_pause_status`.
- Global configuration/default state initialized or changed here includes `__kmp_dflt_team_nth`, `__kmp_dflt_team_nth_ub`, `__kmp_max_nth`, `__kmp_cg_max_nth`, `__kmp_teams_max_nth`, `__kmp_dflt_blocktime`, `__kmp_monitor_wakeups`, `__kmp_bt_intervals`, `__kmp_library`, `__kmp_static`, barrier branch/pattern arrays, `__kmp_env_checks`, `__kmp_foreign_tp`, dynamic-mode fields, `__kmp_threads_capacity`, `__kmp_tp_capacity`, `__kmp_thread_pool`, `__kmp_team_pool`, `__kmp_threads`, `__kmp_root`, `__kmp_all_nth`, and `__kmp_nth`.
- Per-thread state modified here includes dispatch counters, construct tracking, current ICVs via `set__nproc`, requested next-team settings (`th_set_nproc`, `th_set_nested_nth`, `th_set_proc_bind`), strict num-thread diagnostics, teams metadata, contention-group roots, OMPT thread state/flags/task data, blocktime ICVs, and `th_used_in_team`.
- Per-team state modified here includes construct/ordered state, dispatch-buffer indices, `t_serialized`-related query interpretation, task-team/implicit-task OMPT data, stack stitching IDs through ITT calls, distributed barrier size, and hidden-helper team pointers.
- Heap allocations in this chunk include the serial initialization thread/root block, nesting-mode arrays, nested `num_threads` list copies, teams contention-group roots, old-thread-list cleanup nodes freed during shutdown, and string-buffer scratch storage.
- External/hardware/tool-facing state includes OMPT callback emission, ITT stack-caller enter/leave, signal handler installation/removal, atfork/atexit registration, libomptarget callback lookup, environment-variable parsing/printing, and optional stats/load-balance state.

## Dependencies

- Data structures and macros come from OpenMP runtime headers included earlier in `kmp_runtime.cpp`, including `kmp_info_t`, `kmp_team_t`, `kmp_root_t`, `kmp_task_team_t`, `kmp_disp_t`, `kmp_str_buf_t`, `ident_t`, `ompt_data_t`, `kmp_flag_*`, `KMP_*` atomics/barriers/asserts/tracing, and feature macros such as `OMPT_SUPPORT`, `KMP_AFFINITY_SUPPORTED`, `KMP_USE_MONITOR`, `USE_LOAD_BALANCE`, `ENABLE_LIBOMPTARGET`, and `KMP_STATS_ENABLED`.
- Initialization depends on earlier/later runtime helpers outside this range: `ompt_pre_init()`, `ompd_init()`, `__kmp_validate_locks()`, `__kmp_init_omptarget()`, `__kmp_init_allocator()`, `__kmp_register_library_startup()`, `__kmp_runtime_initialize()`, `__kmp_env_initialize()`, `__kmp_register_root()`, `__kmp_common_initialize()`, `__kmp_register_atfork()`, `__kmp_internal_end_atexit()`, `__kmp_install_signals()`, `ompt_post_init()`, `__kmp_assign_root_init_mask()`, and `__kmp_resume_if_hard_paused()`.
- Fork/join and invocation depend on `__kmp_fork_call()`, `__kmp_join_call()`, `__kmp_fork_barrier()`, `__kmp_join_barrier()`, `__kmp_invoke_microtask()`, `__kmp_finish_implicit_task()`, `__kmp_push_parallel()`, `__kmp_pop_parallel()`, task-team helpers, and OMPT/ITT callback infrastructure defined elsewhere.
- Teams sizing depends on global policy variables such as `__kmp_nteams`, `__kmp_teams_thread_limit`, `__kmp_teams_max_nth`, `__kmp_reserve_warn`, task ICVs, and warning/fatal message catalog support.
- Cleanup depends on shutdown callers from earlier chunks, especially `__kmp_internal_end()`, `__kmp_internal_end_library()`, and `__kmp_internal_end_thread()`, plus allocator, lock, threadprivate, affinity, hierarchy, i18n, stats, and OMPD cleanup helpers.
- Affinity formatting depends on topology/team query helpers, `__kmp_get_ancestor_thread_num()`, `__kmp_expand_host_name()`, `getpid()`, `__kmp_gettid()`, affinity mask stringification, and `kmp_str_buf_t` APIs.
- Reduction selection depends on compiler lowering conventions for atomic/tree reduction metadata, `__kmp_get_team_num_threads()`, `__kmp_force_reduction_method`, packed reduction constants, and build-time architecture/OS macros.
- Hidden-helper code depends on helper synchronization functions, `__kmpc_master()`, `__kmpc_fork_call()`, root registration, and hidden-helper task consumers elsewhere in the OpenMP tasking runtime.

## Risks And Invariants

- Initialization order is a central invariant. Serial state must exist before middle state; middle state must exist before parallel state; hidden-helper state must be initialized only after parallel state. Taking `__kmp_initz_lock` in the wrong order can deadlock, and the hidden-helper code explicitly documents one such ordering hazard.
- `__kmp_do_serial_initialize()` is only partially visible in this chunk. Any reasoning about its locals (`i`, `size`, `gtid`) or preconditions requires the preceding chunk.
- Reinitialization is only partially supported. Serial initialization logs a TODO when `g_done` is set, while parallel initialization spins forever if initialization is attempted during shutdown. Cleanup deliberately nulls pools even if prior shutdown leaked memory.
- Thread/root array allocation and cleanup rely on `__kmp_threads` and `__kmp_root` sharing a single allocated block. Freeing `__kmp_root` separately would be incorrect.
- Lock-protected double-checks guard serial/middle/parallel/hidden-helper initialization. Changing non-atomic reads/writes or removing `TCR_4`/`TCW_SYNC_4` style accesses risks races between sibling root threads.
- Teams sizing must keep `num_teams * num_threads` within `__kmp_teams_max_nth` and must keep at least one thread per team. User-facing warnings are intentionally rate-limited by `__kmp_reserve_warn`.
- The teams path depends on special join behavior: `__kmp_teams_master()` calls `__kmp_join_call(..., 1)` to skip a join barrier because workers remain parked in a fork barrier for inner parallel regions.
- OMPT state transitions are delicate. The code distinguishes teams barriers from implicit parallel barriers and emits callbacks only for specific states and thread roles. Misclassifying `parallel_flags` can produce incorrect tool traces.
- `__kmp_aux_capture_affinity_field()` constructs a `snprintf` format string in a fixed 20-byte buffer and intentionally truncates width parsing to eight digits. Parser pointer advancement for invalid long names is part of the API behavior.
- `__kmp_determine_reduction_method()` contains architecture/OS-specific compile-time branches with `#error` fallbacks. Adding a new platform requires updating this decision table or builds fail.
- `__kmp_resume_if_soft_paused()`, `__kmp_resize_dist_barrier()`, and `__kmp_add_threads_to_team()` use spin loops and wakeups around suspend/barrier state. Incorrect state transitions can hang workers or return before all workers have left/rejoined the team.
- Hidden-helper defaults differ by OS: Linux enables eight hidden-helper threads by default; other platforms default to disabled with zero helper threads. Code using helper arrays must tolerate disabled helpers.
- `__kmp_set_nesting_mode_threads()` assumes nesting arrays allocated by `__kmp_init_nesting_mode()` and topology initialized by middle initialization. The core-count adjustment uses topology ratios and can divide by an earlier level value, so topology invariants matter.
- Disabled-feature export stubs must match exported symbol names expected by build/link scripts. Removing them can break dynamic symbol contracts even when the corresponding feature is off.

## Unresolved Cross-Chunk References

- Lines before 7067 contain the start of `__kmp_do_serial_initialize()`, its local declarations, OMPT pre-init, and any preconditions that lead into this chunk.
- Earlier chunks define root/thread registration, team allocation/freeing, fork-call/join-call orchestration, worker launch, internal shutdown, library registration, and many helpers called here.
- Header definitions for runtime structures, atomics, memory barriers, tracing, task/team ICV setters, OMPT/ITT interfaces, and platform feature macros are outside this source chunk.
- Hidden-helper wait/release/signal functions and hidden-helper task execution paths are outside this chunk, so this report can describe initialization synchronization but not full helper task scheduling semantics.
- Reduction-method constants and packed encoding are external. This chunk selects values but does not show how callers execute the selected reduction protocol.
- Affinity topology classes and mask formatting helpers are outside this chunk; the parser's field names are visible, but the exact topology/mask representation is not.
- Cleanup correctness depends on shutdown paths that call `__kmp_cleanup()` with `__kmp_initz_lock` held; those caller-side guarantees are not visible in this range.
- The file ends in this chunk, so there are no later same-file references after line 9388.
