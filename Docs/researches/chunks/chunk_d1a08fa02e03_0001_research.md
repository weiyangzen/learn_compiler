# Chunk Research: chunk_d1a08fa02e03_0001

Source: `sources/linux/kernel/sched/core.c`
Line range: 1-9876

## Scope

This chunk covers the Linux scheduler core from file setup through the beginning of CFS bandwidth cgroup controls. It includes exported scheduler tracepoints, per-CPU runqueue storage, runqueue locking, rq clock maintenance, wake queues, rescheduling, nohz support, utilization clamping, enqueue/dequeue primitives, CPU affinity and migration, wakeup paths, fork/new-task setup, preemption notifier hooks, context switching, scheduler tick handling, preemption model plumbing, I/O scheduling wrappers, task-state diagnostics, idle and CPU hotplug setup, scheduler initialization, debug atomic-sleep checks, and most of the CPU cgroup/task-group management up to `tg_get_cfs_burst()`.

## APIs and Entry Points

- Tracepoint exports: `ipi_send_cpu`, `ipi_send_cpumask`, PELT/utilization tracepoints, scheduler-entry/exit tracepoints, need-resched tracepoint, and deadline server tracepoints are exported for modules and instrumentation.
- Global scheduler state: `runqueues`, `sched_rnd_state`, `sysctl_sched_features`, `sysctl_resched_latency_warn_ms`, `sysctl_resched_latency_warn_once`, `sysctl_sched_nr_migrate`, and `scheduler_running`.
- Core scheduling APIs under `CONFIG_SCHED_CORE`: `sched_core_enqueue()`, `sched_core_dequeue()`, `sched_core_get()`, `sched_core_put()`, plus CPU-start/deactivate/dying helpers and core-wide `pick_next_task()`.
- Runqueue and task locking APIs: `raw_spin_rq_lock_nested()`, `raw_spin_rq_trylock()`, `double_rq_lock()`, `___task_rq_lock()`, and `_task_rq_lock()`.
- Clock and tick APIs: `update_rq_clock()`, `hrtick_start()`, `sched_tick()`, nohz remote tick helpers, and `sched_tick_offload_init()`.
- Wake queue and wakeup APIs: `wake_q_add()`, `wake_q_add_safe()`, `wake_up_q()`, `resched_curr()`, `resched_curr_lazy()`, `resched_cpu()`, `wake_up_nohz_cpu()`, `try_to_wake_up()`, `wake_up_process()`, `wake_up_state()`, `default_wake_function()`, and `wake_up_new_task()`.
- Task runqueue APIs: `enqueue_task()`, `dequeue_task()`, `activate_task()`, `deactivate_task()`, `task_curr()`, `wakeup_preempt()`, `wait_task_inactive()`, and `task_call_func()`.
- Affinity and migration APIs: `migrate_disable()`, `migrate_enable()`, `___migrate_enable()`, `set_cpus_allowed_common()`, `set_cpus_allowed_force()`, `dup_user_cpus_ptr()`, `release_user_cpus_ptr()`, `__set_cpus_allowed_ptr()`, `set_cpus_allowed_ptr()`, `force_compatible_cpus_allowed_ptr()`, `relax_compatible_cpus_allowed_ptr()`, `set_task_cpu()`, NUMA `migrate_swap()`, `kick_process()`, `sched_exec()`, and `migrate_task_to()`.
- Fork/setup APIs: `sched_fork()`, `sched_cgroup_fork()`, `sched_cancel_fork()`, `sched_post_fork()`, and `to_ratio()`.
- Context-switch and scheduling APIs: `schedule_tail()`, `schedule()`, `schedule_idle()`, `schedule_user()`, `schedule_preempt_disabled()`, `schedule_rtlock()`, `preempt_schedule()`, `preempt_schedule_notrace()`, `preempt_schedule_irq()`, and `do_task_dead()`.
- Statistics and query APIs: `nr_running()`, `single_task_running()`, `nr_context_switches_cpu()`, `nr_context_switches()`, `nr_iowait_cpu()`, `nr_iowait()`, `task_sched_runtime()`, `cpu_curr_snapshot()`, and `get_wchan()`.
- Dynamic preemption/sysctl APIs: `sched_dynamic_mode()`, `sched_dynamic_update()`, `preempt_model_str()`, NUMA balancing sysctl handler, schedstats sysctl handler, and uclamp sysctl handler.
- Diagnostics APIs: `sched_show_task()`, `show_state_filter()`, `__might_sleep()`, `__might_resched()`, `__cant_sleep()`, `__cant_migrate()`, and `normalize_rt_tasks()`.
- CPU lifecycle APIs: `init_idle()`, `sched_cpu_activate()`, `sched_cpu_deactivate()`, `sched_cpu_starting()`, `sched_cpu_wait_empty()`, `sched_cpu_dying()`, `sched_init_smp()`, `sched_init()`, and `migration_init()`.
- CPU cgroup/task-group APIs: `sched_create_group()`, `sched_online_group()`, `sched_destroy_group()`, `sched_release_group()`, `sched_move_task()`, CPU cgroup css lifecycle callbacks, cgroup attach/cancel hooks, uclamp cgroup file handlers, group weight read/write, and the start of CFS bandwidth controls through `tg_get_cfs_burst()`.

## Control Flow

The normal scheduling flow is centered on `__schedule()`. Public scheduling wrappers prepare the call with preemption disabled, optional worker/IO plug handling, and mode selection. `__schedule()` records trace entry, validates context, disables IRQs, locks the local rq, updates clocks, optionally blocks the previous task, picks a next task, updates `rq->curr`, accounts PSI and switch stats, emits `trace_sched_switch`, and calls `context_switch()`. If no task switch occurs, it runs balance callbacks, handles hrtick exit, and unlocks the rq directly.

Task selection first uses `__pick_next_task()`, which either fast-paths all-fair runqueues through `pick_next_task_fair()` or walks active scheduler classes. With `CONFIG_SCHED_CORE`, `pick_next_task()` performs core-wide SMT selection using core cookies. It can force idle sibling CPUs when no compatible cookie task exists, tracks forced-idle accounting, stores sibling `core_pick` choices, and reschedules siblings to satisfy core-scheduling isolation.

Wakeup flow starts in `try_to_wake_up()`. Current-task wakeups are handled locklessly under program-order assumptions. Other wakeups take `p->pi_lock`, match `p->__state` or `p->saved_state`, handle already-runnable tasks through `ttwu_runnable()`, mark dequeued tasks `TASK_WAKING`, wait for or offload around `p->on_cpu`, select a target rq with `select_task_rq()`, migrate with `set_task_cpu()` if needed, and enqueue through either `ttwu_queue_wakelist()` or `ttwu_queue()`. `sched_ttwu_pending()` drains remote wake lists on the target CPU.

Enqueue/dequeue flow is intentionally layered. `activate_task()` calls `enqueue_task()` and sets `p->on_rq = TASK_ON_RQ_QUEUED`; `deactivate_task()` sets `TASK_ON_RQ_MIGRATING` before `dequeue_task()`. `enqueue_task()` updates rq clocks, uclamp rq state, scheduler-class state, PSI, sched-info, and core-scheduling rb-tree state. `dequeue_task()` reverses those in an order that preserves delayed dequeue and uclamp correctness.

Affinity changes flow through `__set_cpus_allowed_ptr()`, which locks the task and rq, intersects with `user_cpus_ptr` when applicable, validates against possible/active/online masks and `PF_NO_SETAFFINITY`, applies the sched-class `set_cpus_allowed()` callback, then delegates to `affine_move_task()`. Migration may be direct for queued tasks, deferred through `migration_pending`, or delegated to `migration_cpu_stop()` when the task is running, waking, or migration-disabled.

CPU hotplug flow uses `sched_cpu_activate()`, `sched_cpu_deactivate()`, `sched_cpu_starting()`, `sched_cpu_wait_empty()`, and `sched_cpu_dying()`. Down paths clear `cpu_active`, set `balance_push_callback`, synchronize RCU so wakeup/affinity paths stop targeting the CPU, offline the rq, deactivate sched_ext/core state, wait for the rq to drain, stop remote ticks, validate no tasks remain except stopper/current, fold load, clear hrtick, and reset core-scheduling ownership.

Fork flow is split across `sched_fork()`, `sched_cgroup_fork()`, `sched_post_fork()`, and `wake_up_new_task()`. New tasks are initialized as `TASK_NEW`, class and priority are normalized/reset as needed, cgroup/autogroup membership is selected, CPU is initially set without migration callbacks, sched-class fork hooks run, mm cid/uclamp/scx post-fork hooks run, and first wakeup selects placement then enqueues with `ENQUEUE_INITIAL`.

## State and Invariants

- `struct rq` is the central per-CPU state object. This chunk initializes and updates `rq->__lock`, `rq->curr`, `rq->donor`, `rq->idle`, class runqueues, `nr_running`, `nr_iowait`, `clock`, `clock_task`, PELT state, nohz flags, balance callbacks, core scheduling fields, hrtick state, hotplug wait state, and root-domain attachment.
- Task execution state relies on separate fields with distinct locking rules: `p->__state`, `p->saved_state`, `p->on_rq`, `p->on_cpu`, `task_cpu(p)`, `p->cpus_mask`, `p->cpus_ptr`, `p->wake_cpu`, `p->migration_pending`, and scheduling-class/private entities (`se`, `rt`, `dl`, `scx`).
- `p->pi_lock` serializes wakeups, state checks, affinity, and priority-inheritance changes. `rq->lock` serializes runqueue membership and scheduling-class structures. Combined `task_rq_lock()` is required when both task and rq state must be stable.
- `TASK_ON_RQ_MIGRATING` is a lockless coordination marker that allows migration without holding both rq locks continuously. Readers loop until migration completes.
- `p->on_cpu` uses release/acquire ordering between `finish_task()` and `try_to_wake_up()` to preserve program order when a sleeping task is woken on another CPU.
- Core scheduling maintains rb-trees of cookied tasks per core leader, `core_task_seq`, `core_pick_seq`, `core_sched_seq`, `core_cookie`, and forced-idle counters. Correctness depends on all SMT sibling rq locks mapping to a stable core lock while core scheduling is enabled.
- Uclamp state is split between task requests (`p->uclamp_req`), task effective active clamps (`p->uclamp`), per-rq bucket refcounts (`rq->uclamp`), system defaults, and optional task-group effective clamps. The static key `sched_uclamp_used` avoids fast-path overhead until userspace enables uclamp.
- Dynamic preemption state is represented by static calls or static keys for `cond_resched`, `might_resched`, `preempt_schedule`, `preempt_schedule_notrace`, `irqentry_exit_cond_resched`, and lazy preemption.
- Cgroup scheduler state includes `root_task_group`, `task_groups`, `task_group_cache`, task-group hierarchy links, fair/RT/ext group allocations, uclamp group clamps, cgroup attach hooks, and early CFS bandwidth fields.

## Dependencies

This chunk depends heavily on scheduler-internal headers and classes: `sched.h`, `stats.h`, `autogroup.h`, `pelt.h`, `smp.h`, `fair_sched_class`, `rt_sched_class`, `dl_sched_class`, `stop_sched_class`, `idle_sched_class`, and optional `ext_sched_class`. Many called functions are implemented in other scheduler files, including fair, RT, deadline, sched_ext, topology, cpuset, PELT, load average, and bandwidth code.

External kernel subsystem dependencies include cpusets, cgroups, workqueues, io_uring workers, block plugs, PSI, delay accounting, perf events, kcov, kprobes/nohz/tick, hrtimers, RCU, membarrier, mm context switching, NUMA balancing, stop-machine/cpu_stop, hotplug, sysctl/procfs, lockdep, tracepoints, rseq, paravirtual time accounting, IRQ time accounting, and architecture hooks (`switch_to`, `switch_mm_irqs_off`, `arch_start_context_switch`, capacity/pressure scaling).

Configuration gates materially change behavior: `CONFIG_SCHED_CORE`, `CONFIG_SCHED_PROXY_EXEC`, `CONFIG_UCLAMP_TASK`, `CONFIG_UCLAMP_TASK_GROUP`, `CONFIG_PREEMPT_DYNAMIC`, `CONFIG_PREEMPTION`, `CONFIG_PREEMPT_RT`, `CONFIG_RT_MUTEXES`, `CONFIG_NO_HZ_COMMON`, `CONFIG_NO_HZ_FULL`, `CONFIG_HOTPLUG_CPU`, `CONFIG_CGROUP_SCHED`, `CONFIG_FAIR_GROUP_SCHED`, `CONFIG_RT_GROUP_SCHED`, `CONFIG_CFS_BANDWIDTH`, `CONFIG_GROUP_SCHED_WEIGHT`, `CONFIG_SCHED_CLASS_EXT`, `CONFIG_NUMA_BALANCING`, `CONFIG_SCHEDSTATS`, `CONFIG_DEBUG_ATOMIC_SLEEP`, and `CONFIG_KGDB_KDB`.

## Risks and Fragile Areas

- Wakeup/schedule ordering is barrier-sensitive. `try_to_wake_up()`, `__schedule()`, `finish_task()`, and `task_rq_lock()` rely on specific `smp_mb__after_spinlock()`, `smp_rmb()`, release/acquire, and control-dependency pairings.
- Affinity changes are self-concurrent and interact with migration-disabled regions. The `set_affinity_pending` lifetime is stack-backed for the first waiter and depends on refcount/completion coordination to avoid use-after-free.
- Core scheduling changes rq locking semantics by mapping sibling rqs to a shared core lock. Enabling/disabling uses static keys, RCU synchronization, and all-sibling locking; mistakes can corrupt lock ordering or leave stale core rb-tree state.
- Proxy execution, when enabled, intentionally keeps blocked mutex donors runnable and may migrate scheduling contexts toward owners. It temporarily drops and reacquires rq locks and must avoid stale `rq->donor`/class references while tasks can move.
- Uclamp fast paths are static-key gated and can be enabled after tasks are already enqueued. The code has defensive checks for unbalanced inc/dec, but bucket refcount and delayed-dequeue ordering remain sensitive.
- CPU hotplug relies on `cpu_active` becoming false before draining normal tasks. Wakeups, per-CPU kthreads, migration-disabled tasks, and stopper/hotplug threads are all special-cased.
- Context switching carries `rq->lock` across `switch_to()` and splits cleanup into `finish_task_switch()`. Bugs here can affect lockdep state, lazy mm drops, membarrier guarantees, task stack lifetime, or `TASK_DEAD` final puts.
- Scheduler tick and nohz-full remote ticks update stats and class time slices from different contexts. Remote tick state intentionally tolerates races but must avoid running on offline CPUs or proxy-exec assumptions.
- Cgroup task-group destruction is RCU-staged. `sched_release_group()` unlinks first, but fair/RT structures are freed after grace periods because stats and bandwidth walkers may still observe groups.
- The chunk ends in the middle of CFS bandwidth support, so invariants around `cfs_constraints_mutex`, `tg_set_cfs_bandwidth()`, and schedulability validation are only partially visible here.

## Unresolved Cross-Chunk References

- Lines after 9876 continue `tg_get_cfs_burst()` and the rest of CFS bandwidth schedulability, cgroup file definitions, v2 CPU controller files, CPU cgroup subsystem registration, mm cid code, and sched-change guards. This chunk sees declarations/calls such as `__cfs_schedulable()` but not all implementations.
- Scheduler class methods are invoked throughout but implemented elsewhere: `enqueue_task`, `dequeue_task`, `pick_next_task`, `pick_task`, `balance`, `task_tick`, `update_curr`, `select_task_rq`, `set_cpus_allowed`, `task_fork`, `task_woken`, `task_dead`, `migrate_task_rq`, and cgroup hooks.
- Fair scheduling helpers are external to this chunk: `pick_next_task_fair()`, `init_cfs_rq()`, `init_tg_cfs_entry()`, `sched_group_set_shares()`, `free_fair_sched_group()`, `alloc_fair_sched_group()`, `online_fair_sched_group()`, `unregister_fair_sched_group()`, CFS bandwidth refill/throttle functions, and delayed dequeue internals.
- RT/deadline helpers are external or partially external: RT group allocation/freeing, runtime bandwidth, `dl_bw_deactivate()`, deadline entity comparisons, DL server setup/stop, and RT attach validation.
- Sched_ext hooks are referenced but defined elsewhere: `scx_*` fork/cgroup/rq hooks, `scx_enabled()`, `task_on_scx()`, `scx_prio_less()`, `scx_can_stop_tick()`, `scx_allow_ttwu_queue()`, and `scx_switched_all()`.
- Architecture and memory-management hooks are assumed: `switch_to()`, `switch_mm_irqs_off()`, `membarrier_switch_mm()`, `mm_cid_switch_to()`, `rseq_sched_switch_event()`, `arch_scale_*`, and lazy TLB helpers.
- The debug and sysctl entry tables continue beyond this range for cgroup CPU controller files, so the complete user-visible CPU cgroup ABI cannot be fully described from this chunk alone.
