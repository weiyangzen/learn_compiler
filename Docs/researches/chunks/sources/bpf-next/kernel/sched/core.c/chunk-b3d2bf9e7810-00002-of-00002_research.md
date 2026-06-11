## `sources/bpf-next/kernel/sched/core.c`

This chunk covers scheduler cgroup interfaces, bandwidth/weight control plumbing, scheduler diagnostics, nice-to-weight constants, MM concurrency ID management, and a helper pair for safely changing a task’s scheduler attributes while it may be queued or running.

Important configuration gates include `CONFIG_CFS_BANDWIDTH`, `CONFIG_GROUP_SCHED_BANDWIDTH`, `CONFIG_RT_GROUP_SCHED`, `CONFIG_GROUP_SCHED_WEIGHT`, `CONFIG_UCLAMP_TASK_GROUP`, `CONFIG_CGROUP_SCHED`, and `CONFIG_SCHED_MM_CID`. The cgroup-facing ABI is defined through `struct cftype` arrays: legacy files such as `shares`, `idle`, `cfs_period_us`, `cfs_quota_us`, `cfs_burst_us`, `stat`, `stat.local`, plus cgroup v2 files such as `weight`, `weight.nice`, `idle`, `max`, `max.burst`, and uclamp controls when enabled.

CFS bandwidth logic normalizes quota/period through `normalize_cfs_quota()` and validates hierarchy with `tg_cfs_schedulable_down()` / `__cfs_schedulable()`. `tg_set_bandwidth()` centralizes period/quota/burst validation: root task group is rejected, values must fit nanosecond conversion, minimum period/quota is 1ms, max period is 1s, quota is capped by `MAX_BW`, and burst cannot exceed quota or overflow quota accounting. When successful, it updates both CFS bandwidth state and the visible `scx_group_set_bandwidth()` hook.

Stats paths expose throttling and burst counters. `cpu_cfs_stat_show()` prints legacy `stat` fields and optionally aggregated `wait_sum` when schedstats are enabled. `cpu_extra_stat_show()` and `cpu_local_stat_show()` provide cgroup v2-style microsecond stats. `throttled_time_self()` sums per-CPU `tg->cfs_rq[i]->throttled_clock_self_time` using `READ_ONCE()`.

Weight control translates between cgroup weight and scheduler weight. `cpu_weight_write_u64()` validates `[CGROUP_WEIGHT_MIN, CGROUP_WEIGHT_MAX]`, maps through `sched_weight_from_cgroup()`, applies `sched_group_set_shares()`, then mirrors to `scx_group_set_weight()`. `cpu_weight_nice_*()` maps between nice values and `sched_prio_to_weight[]`. The static arrays `sched_prio_to_weight[40]` and `sched_prio_to_wmult[40]` are scheduler constants used for nice-level CPU share math and reciprocal multiplication.

RT group scheduling adds `rt_runtime_us` and `rt_period_us` cgroup files when enabled. A boot parameter parser, `setup_rt_group_sched()`, handles `rt_group_sched=0|1` and toggles the `rt_group_sched` static key before `cpu_rt_group_init()` registers legacy RT cftypes.

`cpu_cgrp_subsys` is the integration point for the CPU cgroup subsystem. It wires lifecycle callbacks, attach/cancel hooks, stat callbacks, legacy/default cftypes, and marks the subsystem as `early_init` and `threaded`.

`CONFIG_SCHED_MM_CID` implements process-wide concurrency ID ownership for RSEQ-visible CIDs. The visible design has two ownership modes: per-task and per-CPU, plus `MM_CID_TRANSIT` during migration between modes. Key functions include `mm_update_max_cids()`, `mm_update_cpus_allowed()`, `sched_mm_cid_fork()`, `sched_mm_cid_exit()`, `sched_mm_cid_before_execve()`, `sched_mm_cid_after_execve()`, and deferred work via `mm_cid_irq_work()` / `mm_cid_work_fn()`. Synchronization depends on `mm_cid.mutex`, `mm_cid.lock`, runqueue locks, memory barriers, irq work, and workqueues.

`sched_change_begin()` / `sched_change_end()` provide a scoped protocol for changing task scheduling state under the runqueue lock. They snapshot class, queue/running state, dequeue and put previous task as needed, then restore with enqueue/set-next and invoke class transition callbacks. Risks here are mostly ordering-sensitive: incorrect flags, changing class without `ENQUEUE_CLASS`, missing clock update, or failing to preserve running/queued state can corrupt scheduler invariants.

Dependencies visible in this chunk include cgroup CSS helpers, kernfs write handlers, `seq_file`, task groups, CFS bandwidth structs, RT group APIs, schedstats, cpumasks, raw spinlocks, mutexes, irq work, workqueues, runqueue locks, tracepoints, and scheduler class callbacks.

Study notes: treat the cgroup files as ABI surfaces, especially `cpu.max`, `cpu.max.burst`, legacy CFS quota files, RT runtime files, and weight/nice mappings. The MM CID section is highly concurrency-sensitive; its comments are part of the design contract and explain why transition bits and barriers exist. The SCX calls show that normal cgroup scheduler controls are mirrored into sched_ext state when updates succeed.
