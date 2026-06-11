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
