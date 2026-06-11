# Research: sources/bpf-next/kernel/sched/core.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/kernel/sched/core.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/kernel/sched/core.c/chunk-b3d2bf9e7810-00001-of-00002_research.md` |
| 2 | 262144-300044 | `Docs/researches/chunks/sources/bpf-next/kernel/sched/core.c/chunk-b3d2bf9e7810-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-b3d2bf9e7810-00001-of-00002`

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

### Chunk 2: `chunk-b3d2bf9e7810-00002-of-00002`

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
