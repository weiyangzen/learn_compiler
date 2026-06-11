# Research: sources/bpf-next/kernel/sched/sched.h

Source group: `group-003935-70fcd4a5fcaa`
Grouped report: `Docs/researches/groups/group-003935-70fcd4a5fcaa_research.md`

## `sources/bpf-next/kernel/sched/sched.h`
- Purpose: master internal scheduler header. It defines scheduler-wide data structures, policy helpers, locking APIs, class interfaces, topology/root-domain state, and many cross-file externs used by the core classes and syscalls.
- Important symbols/configuration:
  - Policy helpers: `idle_policy()`, `fair_policy()`, `rt_policy()`, `dl_policy()`, `valid_policy()`.
  - Weight/capacity math: `scale_load()`, `scale_load_down()`, `NICE_0_LOAD`, `cap_scale()`, `sched_weight_from_cgroup()`, `sched_weight_to_cgroup()`.
  - Runqueue structures: `struct rq`, `cfs_rq`, `rt_rq`, `dl_rq`, plus `root_domain`, `sched_group`, `sched_group_capacity`, `perf_domain`.
  - Class interface: `struct sched_class` with enqueue/dequeue, pick, migration, tick, switch, reweight, and cgroup hooks.
  - Locking/ordering: `rq_lock*()`, `task_rq_lock()`, `double_rq_lock()`, `rq_order_less()`, `rq_pin_lock()`, `rq_clock*()` invariants.
  - Feature/config gating is pervasive: `CONFIG_FAIR_GROUP_SCHED`, `CONFIG_SCHED_CORE`, `CONFIG_SCHED_CLASS_EXT`, `CONFIG_UCLAMP_TASK`, `CONFIG_NUMA`, `CONFIG_PSI`, `CONFIG_SCHED_MM_CID`, `CONFIG_CGROUP_SCHED`, `CONFIG_CPU_FREQ`.
- Dependencies: pulls in a very large set of scheduler, cgroup, cpumask, tracing, locking, timer, topology, and MM headers, plus internal scheduler headers `cpupri.h`, `cpudeadline.h`, `stats.h`, and `ext.h`.
- Integration role:
  - Shared contract for all scheduler classes (`stop`, `dl`, `rt`, `fair`, `idle`, optional `ext`).
  - Centralizes per-CPU state (`runqueues`) and task/runqueue migration helpers.
  - Exposes hooks used by stats, topology, swait, syscalls, CPUFreq, PSI, and NUMA balancing.
- Risks:
  - Heavy config combinatorics create many compile-time code paths and different struct layouts.
  - Concurrency is subtle: RCU, raw spinlocks, IRQ state, lockdep pinning, and explicit memory barriers (`smp_wmb`, `smp_store_release`, 32-bit `u64_u32_*` helpers).
  - Scheduler class ordering is linker-section based and reversed; misuse can break dispatch precedence.
  - Clock-update correctness is guarded by `RQCF_*`; accessing `rq_clock()` without the required update/lock discipline is hazardous.
- Study notes:
  - Start with `struct rq`, `struct sched_class`, `set_task_rq()/__set_task_cpu()`, and the `rq_lock` helpers.
  - Then trace policy transitions via `sched_change_ctx`, enqueue/dequeue flags, and `put_prev_set_next_task()`.
  - For topology/load balancing, the key bridge types are `root_domain`, `sched_domain`, and `sched_group`.
