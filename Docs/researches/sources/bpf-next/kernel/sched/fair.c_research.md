# Research: sources/bpf-next/kernel/sched/fair.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/kernel/sched/fair.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/kernel/sched/fair.c/chunk-5c8de785f100-00001-of-00002_research.md` |
| 2 | 262144-394904 | `Docs/researches/chunks/sources/bpf-next/kernel/sched/fair.c/chunk-5c8de785f100-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-5c8de785f100-00001-of-00002`

## `sources/bpf-next/kernel/sched/fair.c`

**Purpose:** Implements the Linux fair scheduling class for `SCHED_NORMAL`/`SCHED_BATCH`, using CFS/EEVDF mechanics for entity ordering, fairness accounting, wakeup preemption, task placement, NUMA balancing, PELT load tracking, cgroup bandwidth throttling, and energy-aware CPU selection. This chunk covers the top and middle of the file through the beginning of load-balancing commentary.

**Important symbols and configuration:**
- Tunables/sysctls: `sysctl_sched_tunable_scaling`, `sysctl_sched_base_slice`, `sysctl_sched_migration_cost`, `sched_cfs_bandwidth_slice_us`, NUMA balancing scan/promote thresholds.
- Boot/sysctl ABI: deprecated `sched_thermal_decay_shift=` is accepted but ignored; `register_sysctl_init("kernel", sched_fair_sysctls)` exposes fair-scheduler knobs.
- Core helpers: `calc_delta_fair()`, `avg_vruntime()`, `entity_eligible()`, `update_deadline()`, `place_entity()`, `pick_eevdf()`.
- Runqueue/tree state: `cfs_rq->tasks_timeline`, `zero_vruntime`, `sum_w_vruntime`, `sum_weight`, augmented rb-tree callbacks tracking `min_vruntime`, `min_slice`, `max_slice`.
- Fair class hooks visible here: `enqueue_task_fair()`, `dequeue_task_fair()`, `pick_next_task_fair()`, `put_prev_task_fair()`, `yield_task_fair()`, `select_task_rq_fair()`, `migrate_task_rq_fair()`.
- Feature/config gates: `CONFIG_FAIR_GROUP_SCHED`, `CONFIG_CFS_BANDWIDTH`, `CONFIG_NUMA_BALANCING`, `CONFIG_NUMA`, `CONFIG_SCHED_SMT`, `CONFIG_SCHED_HRTICK`, `CONFIG_NO_HZ_COMMON`, `CONFIG_NO_HZ_FULL`, `CONFIG_SYSCTL`, `CONFIG_JUMP_LABEL`, `CONFIG_ARCH_SUPPORTS_INT128`.

**Dependencies:**
- Internal scheduler headers: `"sched.h"`, `"stats.h"`, `"autogroup.h"`, `"pelt.h"`.
- Kernel facilities: rbtrees, RCU, raw spinlocks, hrtimers, task work, cpumasks, cpuidle, cpufreq, energy model, NUMA/mempolicy, mm/VMA scanning, cgroups, uclamp, tracepoints.
- Architecture hooks: `arch_asym_cpu_priority()`, `arch_scale_cpu_capacity()`, topology/capacity helpers, `asm/switch_to.h`.

**Integration role:**
- Provides fair-class runtime accounting via `update_curr()` and `update_se()`, including proxy-exec-aware accounting against `rq->donor`/`rq->curr`.
- Selects runnable entities using EEVDF: eligibility is based on virtual lag, and choice is by earliest virtual deadline among eligible entities.
- Integrates with scheduler class switching through enqueue/dequeue/pick/put/yield operations.
- Feeds PELT utilization into cpufreq and energy-aware scheduling through `cpu_util*()`, `effective_cpu_util()`, and `find_energy_efficient_cpu()`.
- Handles cgroup/group scheduling by walking sched-entity hierarchies and propagating group load/util averages.
- Implements CFS bandwidth quota throttling with per-task-group `cfs_bandwidth`, hrtimer period/slack timers, throttled cfs_rq lists, and task-work based throttling.
- Implements automatic NUMA balancing via task fault statistics, preferred-node selection, page promotion throttling, VMA scanning, and task migration/swap attempts.

**Risks and sharp edges:**
- Arithmetic overflow is a recurring concern in vruntime averages and weighted lag; code uses `check_mul_overflow()`, `__int128` when available, `sum_shift`, clamps, and `WARN_ON_ONCE()` guards.
- Scheduler correctness depends on subtle invariants: current entity may not be in the rb-tree, delayed entities remain on-rq, `sum_w_vruntime` must track rb-tree membership, and group cfs_rq leaf lists must remain child-before-parent.
- Locking is dense: rq locks, task rq locks, RCU, raw spinlocks, hrtimer locks, mmap read locks, and task_work callbacks all interact.
- NUMA balancing mutates task/mm/VMA state opportunistically and intentionally accepts some statistical races, using `READ_ONCE()`/`WRITE_ONCE()` where needed.
- CFS bandwidth throttling has complex race handling around async unthrottle, CPU hotplug, limbo lists, task migration, and tasks returning to userspace.
- `sched_feat()` gates many behavioral paths; runtime behavior can differ substantially depending on scheduler feature flags.
- Energy-aware placement depends on capacity, uclamp, IRQ pressure, perf domains, and root-domain overutilization state, so incorrect capacity data can skew placement.

**Study notes:**
- Start with the EEVDF flow: `enqueue_entity()` -> `place_entity()` -> rb-tree insert -> `pick_eevdf()` -> `set_next_entity()` -> `update_curr()`/`update_deadline()`.
- Track three time concepts separately: actual execution time, virtual runtime, and virtual deadline.
- For group scheduling, follow `for_each_sched_entity()` upward; many task operations repeat at every hierarchy level.
- For load accounting, distinguish instantaneous `load.weight` from PELT `avg.load_avg`, `util_avg`, and `runnable_avg`.
- For wakeup placement, read `select_task_rq_fair()` as layered fast paths: current CPU hints, EAS, wake affinity, idle sibling scan, then domain balancing.
- For throttling, separate quota accounting (`runtime_remaining`) from dequeue side effects and delayed user-return task work.
- This is a partial chunk; later load-balancing implementation details are introduced but not visible here.

### Chunk 2: `chunk-5c8de785f100-00002-of-00002`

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
