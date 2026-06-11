## `sources/bpf-next/kernel/rcu/srcutree.c`
Implements hierarchical SRCU (“sleepable RCU”) for the Tree RCU configuration: `srcu_struct` initialization, reader accounting, grace-period state machine, callback queuing/invocation, polling APIs, barriers, and diagnostics. It supports dynamic sizing from a simple per-CPU layout to a combining-tree layout (`SRCU_SIZE_SMALL` to `SRCU_SIZE_BIG`) to trade memory for scalability.

Important symbols and configuration:
- Module params tune behavior at runtime: `exp_holdoff`, `counter_wrap_check`, `convert_to_big`, `big_cpu_lim`, `small_contention_lim`, `srcu_retry_check_delay`, `srcu_max_nodelay_phase`, `srcu_max_nodelay`.
- Initialization path is split across `init_srcu_struct_data()`, `init_srcu_struct_nodes()`, and `init_srcu_struct_fields()`. Static instances are lazily finalized by `check_init_srcu_struct()`.
- Reader fast paths are `__srcu_read_lock()` / `__srcu_read_unlock()` and NMI-safe variants. Ordering relies on the documented barriers `B`, `C`, `D`, `E`.
- GP machinery centers on `srcu_gp_start()`, `srcu_advance_state()`, `srcu_gp_end()`, `process_srcu()`, and `srcu_reschedule()`.
- Callback flow is `__call_srcu()` -> `srcu_gp_start_if_needed()` -> per-CPU `rcu_segcblist` enqueue/advance/accelerate -> `srcu_invoke_callbacks()`.
- Public APIs exported here include `init_srcu_struct*`, `cleanup_srcu_struct`, `call_srcu`, `synchronize_srcu*`, polling helpers, `srcu_barrier`, `srcu_expedite_current`, and torture/debug helpers.

Dependencies and integration:
- Depends heavily on generic RCU helpers from `rcu.h` and segmented callback lists from `rcu_segcblist.h`.
- Uses per-CPU storage, raw spinlocks, workqueues, timers, `irq_work`, completions, and mutexes from core kernel infrastructure.
- Integrates with module lifecycle via the notifier at the end of the file so module-scoped static `srcu_struct`s get percpu allocation and cleanup.
- `CONFIG_DEBUG_LOCK_ALLOC`, `CONFIG_NEED_SRCU_NMI_SAFE`, and `CONFIG_MODULES` materially change behavior and exported entry points.

Risks and tricky areas:
- Memory-ordering is central: GP correctness depends on the paired barriers around reader counters and GP sequence updates. Any refactor around `srcu_flip()` or `srcu_readers_active_idx_check()` is high risk.
- Static SRCU lazy init is intentionally racy-looking but synchronized via `srcu_gp_seq_needed`; missing the acquire/release pairing would break first-use safety.
- The small-to-big transition is multi-phase and partially asynchronous. Callers touching `mynode` or tree state must respect `srcu_size_state`.
- Cleanup is intentionally conservative: if callbacks, readers, or GPs are still active, the code warns and leaks instead of tearing down unsafely.

Study notes:
- Read this as three subsystems: reader counters, GP sequencing, and callback segmentation.
- The most important invariants are “old readers counted on both indexes must drain” and “callback acceleration must not overrun GP sequencing”.
- `srcu_should_expedite()` and `srcu_expedite_current()` are policy layers on top of the core GP engine, not separate synchronization mechanisms.

## `sources/bpf-next/kernel/rcu/sync.c`
Provides `rcu_sync`, a lightweight RCU-based reader/writer coordination helper that forces readers off a fast path during an update window, then restores the fast path after grace periods. It is a small state machine optimized for repeated nearby `enter`/`exit` pairs.

Important symbols and configuration:
- State enum: `GP_IDLE`, `GP_ENTER`, `GP_PASSED`, `GP_EXIT`, `GP_REPLAY`.
- `rcu_sync_init()` zeroes the object and initializes the embedded waitqueue.
- `rcu_sync_enter()` increments `gp_count`, transitions `GP_IDLE -> GP_ENTER`, and either waits synchronously via `synchronize_rcu()` for the first transition or blocks on `gp_wait` for already-active transitions.
- `rcu_sync_exit()` decrements `gp_count`; when the last updater exits it either schedules an RCU callback (`GP_PASSED -> GP_EXIT`) or records `GP_REPLAY` so a later callback extends the sequence.
- `rcu_sync_func()` is the callback-driven state reconciler. It either marks readers as safely on slow path (`GP_PASSED`), requeues work for a replayed exit, or returns to `GP_IDLE`.
- `rcu_sync_dtor()` waits on `rcu_barrier()` if callbacks may still be outstanding.

Dependencies and integration:
- Depends on `linux/rcu_sync.h` for the data structure/API shape and on regular RCU (`call_rcu_hurry()`, `synchronize_rcu()`, `rcu_barrier()`).
- Synchronization is via the waitqueue’s internal spinlock (`rss_lock`) plus `gp_count`/`gp_state`.
- Integration role is infrastructural: other code can gate a fast read-side path on `rcu_sync_is_idle()` and use this file to switch readers to a slow path during updates.

Risks and study notes:
- The subtlety is state compression: closely spaced enter/exit pairs intentionally avoid redundant GPs. `GP_REPLAY` is the key “exit arrived while previous exit callback still in flight” case.
- Destructor correctness depends on the invariant that any non-idle state might still have a queued callback; hence the `rcu_barrier()` fallback.
- This file is much simpler than SRCU/Tasks RCU, but it is easy to break by changing when `gp_count` is sampled versus when callbacks are rearmed.

## `sources/bpf-next/kernel/rcu/tasks.h`
Houses most of the generic and flavor-specific implementation for Tasks RCU under `CONFIG_TASKS_RCU_GENERIC`, including classic Tasks RCU, rude Tasks RCU, self-tests, callback queuing, barrier handling, GP kthreads, stall reporting, and the `CONFIG_TASKS_TRACE_RCU` mapping to `SRCU_FAST`.

Important symbols and configuration:
- Core generic types are `struct rcu_tasks_percpu` and `struct rcu_tasks`. They combine per-CPU segmented callback queues, barrier state, GP sequencing (`tasks_gp_seq`), a GP kthread, and flavor-specific function pointers (`gp_func`, `pregp_func`, `pertask_func`, `holdouts_func`, `postgp_func`).
- `DEFINE_RCU_TASKS(...)` instantiates a flavor with percpu storage and default parameters.
- Runtime knobs via module params: `rcu_task_stall_timeout`, `rcu_task_stall_info`, `rcu_task_stall_info_mult`, `rcu_task_enqueue_lim`, `rcu_task_contend_lim`, `rcu_task_collapse_lim`, `rcu_task_lazy_lim`, and `rcu_tasks_lazy_ms`.
- Generic callback machinery: `cblist_init_generic()`, `call_rcu_tasks_generic()`, `rcu_tasks_need_gpcb()`, `rcu_tasks_invoke_cbs()`, `rcu_tasks_one_gp()`, `rcu_tasks_kthread()`, `synchronize_rcu_tasks_generic()`, `rcu_barrier_tasks_generic()`.
- Classic Tasks RCU uses tasklist scanning via `rcu_tasks_wait_gp()`, `rcu_tasks_pertask()`, `rcu_tasks_postscan()`, `check_all_holdout_tasks()`, `rcu_tasks_postgp()`, and exit-path hooks `exit_tasks_rcu_start()` / `exit_tasks_rcu_finish()`.
- Rude Tasks RCU uses `schedule_on_each_cpu()` in `rcu_tasks_rude_wait_gp()` to force quiescent states.
- `CONFIG_TASKS_TRACE_RCU` bypasses the generic engine and simply exposes `DEFINE_SRCU_FAST(rcu_tasks_trace_srcu_struct)`.

Dependencies and integration:
- Depends on `rcu_segcblist.h` and broader RCU APIs such as `wait_rcu_gp_state()`, `synchronize_rcu()`, `get_state_synchronize_rcu()`, and `poll_state_synchronize_rcu()`.
- Integrates with the scheduler/task model: it scans `for_each_process_thread()`, uses `task_struct` fields like `on_rq`, `nvcsw`, per-task holdout state, idle-task checks, and CPU affinity/housekeeping.
- Initial setup is split between `tasks_cblist_init_generic()` during early init and `rcu_init_tasks_generic()` / `rcu_spawn_tasks_*_kthread()` later.

Risks and tricky areas:
- Classic Tasks RCU correctness relies on specific scheduler and exit-path properties, especially the split handling of tasks leaving the tasklist. The comments around `rcu_tasks_postscan()` and `rcu_tasks_postgp()` are essential.
- Callback queue scaling is adaptive: enqueue/dequeue limits can expand to per-CPU or collapse back to CPU 0. That logic crosses normal locking with RCU-style publish/observe (`smp_store_release`, `smp_load_acquire`) and is easy to regress.
- Stall reporting and self-tests are compiled conditionally and may affect boot/debug behavior without affecting core semantics.
- This header is implementation-heavy; despite the `.h` suffix it effectively contains major runtime code paths.

Study notes:
- Best mental model: one generic callback engine plus flavor-specific GP acquisition logic.
- For classic Tasks RCU, understand the sequence `pregp -> task scan -> holdout draining -> postgp synchronize_rcu`.
- For trace Tasks RCU, note that the visible implementation is intentionally minimal because semantics are delegated to SRCU-fast elsewhere.

## `sources/bpf-next/kernel/rcu/tiny.c`
Implements Tiny RCU for minimal/UP-style configurations: a single global callback list, trivial grace-period progression, and polling helpers. It is the stripped-down alternative to Tree RCU and assumes quiescent states are easy to detect on a uniprocessor-style system.

Important symbols and configuration:
- Global state is `struct rcu_ctrlblk rcu_ctrlblk` with one callback list and `gp_seq`.
- `rcu_qs()` marks a quiescent state, advances `gp_seq`, and promotes queued callbacks to “done” by moving `donetail`.
- `rcu_sched_clock_irq()` reports quiescent states from timer interrupts or forces rescheduling if callbacks are pending.
- `call_rcu()` appends to the single callback list and nudges CPU 0 if the current task is idle.
- `rcu_process_callbacks()` is the `RCU_SOFTIRQ` handler body registered in `rcu_init()`.
- `synchronize_rcu()` is trivial here: because a legal caller cannot already be in an RCU read-side critical section, it just bumps `gp_seq` under preemption disable.
- Polling/barrier helpers: `rcu_barrier()`, `get_state_synchronize_rcu()`, `start_poll_synchronize_rcu()`, `poll_state_synchronize_rcu()`, and torture-only GP formatting helpers.

Dependencies and integration:
- Depends on core interrupt/softirq infrastructure, `rcupdate_wait.h`, and common RCU debug/trace hooks from `rcu.h`.
- Initializes Tiny RCU in `rcu_init()` by opening `RCU_SOFTIRQ`, running early boot tests, and calling `tasks_cblist_init_generic()` for Tasks RCU callback setup.
- Uses `call_rcu_hurry` in `rcu_barrier()` through `wait_rcu_gp()`.

Risks and study notes:
- This implementation is intentionally minimal; correctness assumptions depend on the Tiny RCU environment rather than sophisticated tree logic.
- The callback list manipulation in `rcu_process_callbacks()` is IRQ-protected, not lock-based. Any attempt to reuse Tree RCU assumptions here would be misleading.
- `synchronize_rcu()` doing almost nothing is a feature, not an omission: on this configuration, the caller’s context and UP semantics provide the guarantee.
- Good file to study first for the high-level RCU lifecycle before reading `srcutree.c`.
