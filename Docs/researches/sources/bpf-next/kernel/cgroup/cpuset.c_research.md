# Research: sources/bpf-next/kernel/cgroup/cpuset.c

Source group: `group-003909-a617b8f7e85b`
Grouped report: `Docs/researches/groups/group-003909-a617b8f7e85b_research.md`

## `sources/bpf-next/kernel/cgroup/cpuset.c`
- Purpose: main cpuset controller implementation for CPU and NUMA-memory placement, covering cgroup v1/v2 behavior, partition roots, task migration, scheduler-domain rebuilds, and hotplug reconciliation.
- Important symbols/configuration: static keys `cpusets_pre_enable_key`, `cpusets_enabled_key`, `cpusets_insane_config_key`; global locks `cpuset_top_mutex`, `cpuset_mutex`, `callback_lock`; global state `top_cpuset`, `subpartitions_cpus`, `isolated_cpus`, `force_sd_rebuild`; partition states `PRS_*`; exported control-file tables `dfl_files` and subsystem descriptor `cpuset_cgrp_subsys`.
- Core flows: `update_cpumask()`, `update_exclusive_cpumask()`, `update_nodemask()`, and `update_prstate()` validate a trial cpuset, mutate configured masks/flags, then propagate effective masks through `update_cpumasks_hier()` / `update_nodemasks_hier()`. Partition-specific CPU accounting is split between local helpers (`update_parent_effective_cpumask()`) and remote helpers (`remote_partition_enable()`, `remote_cpus_update()`, `remote_partition_disable()`).
- Dependencies: cgroup core iteration/hooks, scheduler affinity APIs, sched-domain partitioning, SCHED_DEADLINE root-domain accounting, housekeeping/isolation APIs, CPU/memory hotplug, mempolicy rebinding, workqueues, RCU, security hooks, task_work.
- Integration role: owns `cpus`, `mems`, `cpus.partition`, `cpus.exclusive`, and effective/debug files; participates in cgroup lifecycle (`css_alloc/online/offline/killed/free`, attach/fork callbacks); keeps scheduler and housekeeping masks aligned with cpuset topology.
- Risks: locking is subtle and explicitly ordered; hotplug paths can invalidate masks mid-update; root/top-cpuset has many special cases; partition validity and `prs_err` transitions are easy to regress; static temp storage in some paths relies on `cpuset_mutex`; `rebuild_sched_domains_locked()` defensively aborts if offline CPUs leak into domain masks because that can panic.
- Study notes: keep separate the user-requested masks (`cpus_allowed`, `mems_allowed`, `exclusive_cpus`) from effective masks; v2 partition semantics are central, especially local vs remote partitions and housekeeping conflicts; `top_cpuset` tracks `cpu_active_mask` rather than `cpu_online_mask`.
