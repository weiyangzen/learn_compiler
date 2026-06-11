## `sources/bpf-next/kernel/sched/core.c`

**Purpose:** Core Linux scheduler implementation: runqueue locking, task wakeup, task migration and CPU affinity, context switching, scheduler tick handling, scheduler initialization, cgroup scheduler plumbing, utilization clamping, preemption models, hotplug behavior, and optional scheduler-core / proxy-execution paths.

**Important symbols/configuration:**
- Per-CPU scheduler state: `DEFINE_PER_CPU_SHARED_ALIGNED(struct rq, runqueues)`, `cpu_rq()`, `this_rq()`, `rq->curr`, `rq->donor`, `rq->idle`.
- Scheduler feature/sysctl globals: `sysctl_sched_features`, `sysctl_sched_nr_migrate`, `sysctl_resched_latency_warn_ms`, `scheduler_running`.
- Core scheduling: `CONFIG_SCHED_CORE`, `sched_core_enqueue()`, `sched_core_dequeue()`, `pick_next_task()` core-wide SMT cookie selection, `sched_core_get()/put()`.
- Wakeup path: `try_to_wake_up()`, `ttwu_queue()`, `ttwu_do_activate()`, `wake_up_process()`, `wake_up_q()`.
- Migration/affinity: `set_task_cpu()`, `__set_cpus_allowed_ptr()`, `affine_move_task()`, `migration_cpu_stop()`, `select_fallback_rq()`.
- Context switch: `__schedule()`, `context_switch()`, `prepare_task_switch()`, `finish_task_switch()`, `schedule()`, `preempt_schedule*()`.
- Tick/accounting: `sched_tick()`, `update_rq_clock()`, `task_sched_runtime()`, `nr_running()`, `nr_context_switches()`, `nr_iowait()`.
- Utilization clamp: `CONFIG_UCLAMP_TASK`, `uclamp_rq_inc/dec()`, `uclamp_eff_get()`, `sysctl_sched_uclamp_handler()`.
- Dynamic preemption: `CONFIG_PREEMPT_DYNAMIC`, `sched_dynamic_update()`, `preempt_model_str()`.
- Cgroup scheduling: `CONFIG_CGROUP_SCHED`, `root_task_group`, `sched_create_group()`, `sched_move_task()`, CPU cgroup callbacks.
- Proxy execution: `CONFIG_SCHED_PROXY_EXEC`, `find_proxy_task()`, `proxy_migrate_task()`, boot arg `sched_proxy_exec`.

**Dependencies:** This file sits at the center of scheduler internals and depends heavily on `sched.h`, scheduler classes (`fair`, `rt`, `dl`, `idle`, optional `ext/scx`), PELT/stat helpers, cpumask/cpuset, hrtimer, RCU, lockdep, perf, PSI, workqueue/io_uring worker hooks, cgroups, NUMA balancing, CPU hotplug, architecture context-switch hooks, and tracepoints. It exports scheduler tracepoints and several symbols used by modules and other kernel subsystems.

**Integration role:** `core.c` coordinates policy-independent scheduler mechanics while delegating class-specific behavior through `struct sched_class` callbacks such as `enqueue_task`, `dequeue_task`, `pick_task`, `pick_next_task`, `task_tick`, `set_cpus_allowed`, `wakeup_preempt`, and `update_curr`. It bridges low-level CPU/runqueue state with public scheduler APIs, system calls, cgroups, CPU hotplug, workqueue/io-wq sleeping notifications, and architecture MM/context-switch code.

**Risks and sharp edges:**
- Concurrency is extremely delicate: many paths rely on exact ordering between `p->pi_lock`, `rq->__lock`, `p->on_rq`, `p->on_cpu`, and task state transitions.
- Wakeup and migration code uses explicit memory barriers; changing load/store ordering can cause lost wakeups, incorrect task placement, or cross-CPU ordering bugs.
- `CONFIG_SCHED_CORE` and `CONFIG_SCHED_PROXY_EXEC` add nontrivial alternate scheduling semantics; changes must preserve cookie matching, forced-idle accounting, donor/current separation, and blocked-on chains.
- CPU affinity changes interact with `migrate_disable()`, hotplug, cpusets, per-CPU kthreads, and pending stopper work.
- `uclamp` fast paths are guarded by static keys; enabling or accounting imbalance can leave stale bucket state if enqueue/dequeue ordering is mishandled.
- Partial chunk ends inside CFS bandwidth code, so later cgroup bandwidth handlers and file registration details are not visible here.

**Study notes:**
- Read locking comments before function bodies; they are part of the design contract.
- Trace the normal lifecycle: `sched_fork()` → `sched_cgroup_fork()` → `wake_up_new_task()` → `try_to_wake_up()` / `schedule()` → `context_switch()` → `finish_task_switch()`.
- For scheduler-class integration, follow calls into `p->sched_class` rather than assuming policy lives here.
- For SMP correctness, focus on `try_to_wake_up()`, `__schedule()`, `finish_task()`, and `set_task_cpu()` as the core ordering triangle.
- For hotplug behavior, study `sched_cpu_activate()`, `sched_cpu_deactivate()`, `balance_push()`, and `sched_cpu_dying()` together.
