## `sources/bpf-next/kernel/sched/fair.c`

Partial view of Linux CFS scheduler implementation focused on load balancing, NUMA/nohz balancing, fair sched-class hooks, and group scheduling support.

**Purpose:** Implements major parts of fair scheduling load balance: selecting busiest groups/runqueues, deciding migration type and imbalance, detaching/attaching tasks, idle/new-idle balancing, NOHZ idle load balancing, CFS group load propagation, and fair scheduler class callbacks.

**Important symbols/configuration:**
- `struct lb_env`: central per-balance context: source/destination rq/cpu, cpumasks, idle state, imbalance, migration type, flags, detached task list.
- `enum group_type`: ordered balancing priority from `group_has_spare` to `group_overloaded`; ordering is used directly by `update_sd_pick_busiest()`.
- `enum migration_type`: load/util/task/misfit migration modes used by `calculate_imbalance()` and `detach_tasks()`.
- Key migration path: `can_migrate_task()` -> `detach_task()` / `detach_tasks()` -> `attach_tasks()`.
- Group/domain stats: `struct sg_lb_stats`, `struct sd_lb_stats`, `update_sg_lb_stats()`, `update_sd_lb_stats()`, `calculate_imbalance()`.
- Source selection: `sched_balance_find_src_group()`, `sched_balance_find_src_rq()`.
- Main balancing loop: `sched_balance_rq()`.
- Periodic/new idle balancing: `sched_balance_domains()`, `sched_balance_newidle()`, `sched_balance_softirq()`, `sched_balance_trigger()`.
- NOHZ path under `CONFIG_NO_HZ_COMMON`: `kick_ilb()`, `nohz_balancer_kick()`, `_nohz_idle_balance()`, `nohz_idle_balance()`.
- Group scheduling under `CONFIG_FAIR_GROUP_SCHED`: hierarchical load helpers, task-group allocation/free/online/unregister, shares/idle setters.
- Core scheduling under `CONFIG_SCHED_CORE`: forced-idle vruntime comparison via `task_vruntime_update()` and `cfs_prio_less()`.
- Final integration point: `DEFINE_SCHED_CLASS(fair)` wires this implementation into scheduler class operations.

**Dependencies visible in chunk:**
- Scheduler topology/domain APIs: `struct sched_domain`, `struct sched_group`, `sched_domain_span()`, `group_balance_mask()`, `capacity_of()`.
- Runqueue/task internals: `struct rq`, `struct task_struct`, CFS entities/rqs, `rq_lock*`, `update_rq_clock()`.
- CPU masks and topology: `cpumask_*`, `cpu_active_mask`, SMT/core helpers, NUMA helpers.
- PELT/load tracking: `update_load_avg()`, `cpu_util_*()`, `cpu_load()`, `task_util_est()`.
- Feature/config gates: `CONFIG_NUMA_BALANCING`, `CONFIG_FAIR_GROUP_SCHED`, `CONFIG_NO_HZ_COMMON`, `CONFIG_SCHED_CORE`, `CONFIG_SCHED_SMT`, `CONFIG_CFS_BANDWIDTH`, `CONFIG_UCLAMP_TASK`.

**Integration role:** This chunk is the fair scheduler’s balancing backend and class registration surface. It connects CFS task/entity accounting to global scheduler decisions, softirq-driven periodic balancing, idle balancing, CPU stopper active balancing, task-group lifecycle, and scheduler class method dispatch.

**Risks / sharp edges:**
- Balance decisions depend on ordered enum values; reordering `group_type` would change behavior.
- Migration checks combine affinity, throttling, cache-hot state, NUMA locality, core-cookie matching, delayed dequeue, blocked state, and active balance; missing one can break correctness or isolation.
- `sched_balance_rq()` mutates destination CPU when handling pinned tasks via `LBF_DST_PINNED`, so callers must not assume `env.dst_cpu` remains the original CPU.
- Locking is delicate: source rq lock, destination rq lock, irq state, RCU, stopper context, and `sched_balance_running` serialization all interact.
- NOHZ balancing uses global flags, masks, barriers, and asynchronous IPIs; ordering bugs can miss blocked-load updates or unnecessary wakeups.
- Group scheduling paths rely on propagating load through hierarchy; stale `cfs_rq` list membership can cause fairness or accounting errors.
- Active balance forcibly migrates running tasks through CPU stopper and must guard inactive CPUs and affinity.

**Study notes:**
- Start with `sched_balance_rq()` as the control-flow hub, then trace outward to group selection, rq selection, detach/attach, and active balance fallback.
- Read `group_type` comments together with `group_classify()`, `update_sd_pick_busiest()`, and `calculate_imbalance()`; those form the decision matrix.
- Compare periodic balance with `sched_balance_newidle()`; new-idle balancing is more latency-sensitive and has separate cost tracking.
- For NUMA behavior, focus on `migrate_degrades_locality()` and `fbq_classify_*()`.
- For cgroups, focus on `task_h_load()`, `update_cfs_rq_h_load()`, `propagate_entity_cfs_rq()`, and task-group share/idle setters.
