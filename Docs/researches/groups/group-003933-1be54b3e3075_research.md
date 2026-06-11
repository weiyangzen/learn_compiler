## `sources/bpf-next/kernel/sched/ext.h`
- Purpose: public-ish scheduler-ext hook surface for core scheduler code. It exposes lifecycle, tick, rq state, fork, setscheduler, idle-update, and cgroup/group-scheduling entry points used by the rest of `kernel/sched/`.
- Important symbols:
  - Core hooks: `scx_tick()`, `scx_pre_fork()`, `scx_fork()`, `scx_post_fork()`, `scx_cancel_fork()`, `scx_rq_activate()`, `scx_rq_deactivate()`, `init_sched_ext_class()`.
  - Policy helpers: `scx_check_setscheduler()`, `task_should_scx()`, `scx_allow_ttwu_queue()`, `task_on_scx()`, `scx_cpuperf_target()`.
  - Idle bridge: `__scx_update_idle()` plus gated wrapper `scx_update_idle()`.
  - Group/cgroup hooks behind `CONFIG_CGROUP_SCHED && CONFIG_EXT_GROUP_SCHED`.
- Configuration model: almost everything is compiled away behind `CONFIG_SCHED_CLASS_EXT`; the `#else` path provides no-op or permissive inline stubs so the rest of the scheduler can call SCX hooks unconditionally.
- Dependencies/integration: depends on core scheduler types like `struct rq`, `task_struct`, `task_group`, `cgroup_taskset`, and global SCX state such as `scx_enabled()` and `ext_sched_class`.
- Risks:
  - Behavior changes sharply by Kconfig; callers must understand that return values like `scx_can_stop_tick()` and `scx_allow_ttwu_queue()` default to permissive behavior when SCX is off.
  - `task_on_scx()` and `scx_cpuperf_target()` are only meaningful when `scx_enabled()` is true.
- Study notes: this header is the thin integration seam between generic scheduler code and the sched_ext implementation; read it first to see what the core expects SCX to provide.

## `sources/bpf-next/kernel/sched/ext_idle.c`
- Purpose: implements built-in idle-CPU tracking and the default SCX CPU-selection policy, plus the BPF kfunc API exposing those facilities to sched_ext programs.
- Important symbols/configuration:
  - Static keys: `scx_builtin_idle_enabled`, `scx_builtin_idle_per_node`, `scx_selcpu_topo_llc`, `scx_selcpu_topo_numa` gate fast paths at runtime.
  - Idle state storage: `struct scx_idle_cpus`, `scx_idle_global_masks`, `scx_idle_node_masks`, and per-CPU temporary masks `local_*_idle_cpumask`.
  - Topology helpers: `llc_weight()/llc_span()`, `numa_weight()/numa_span()`, `llc_numa_mismatch()`, `scx_idle_update_selcpu_topology()`.
  - Selection path: `scx_select_cpu_dfl()` is the core policy engine; it prioritizes full-idle SMT cores, previous CPU reuse, SMT sibling reuse, LLC locality, NUMA locality, then any idle CPU.
  - Idle mask maintenance: `scx_idle_init_masks()`, `update_builtin_idle()`, `__scx_update_idle()`, `scx_idle_enable()`, `scx_idle_disable()`.
  - BPF ABI surface: `scx_bpf_select_cpu_dfl()`, `__scx_bpf_select_cpu_and()`, `scx_bpf_pick_idle_cpu[_node]()`, `scx_bpf_pick_any_cpu[_node]()`, idle-cpumask getters, and BTF registration via `scx_kfunc_set_idle` / `scx_kfunc_set_select_cpu`.
- Dependencies/integration:
  - Includes `ext_idle.h`, and uses scheduler topology (`sd_llc`, `sd_numa`, `sched_domain`, `sched_group`), cpumask/nodemask helpers, rq locking, RCU, static branches, and SCX internals like `scx_root`, `SCX_CALL_OP`, `ops_cpu_valid()`, `scx_prog_sched()`, `scx_locked_rq()`.
  - Bridges core idle transitions to BPF-visible helpers; if `ops.update_idle()` is present without `SCX_OPS_KEEP_BUILTIN_IDLE`, many helpers become intentionally unavailable.
- Risks:
  - Idle masks are deliberately racy in places for performance; correctness relies on self-correction and test-and-clear claiming.
  - `pick_idle_cpu_from_online_nodes()` is explicitly `O(N^2)` in NUMA node count.
  - `BUG_ON()` allocation failures make init fatal rather than recoverable.
  - Locking rules are subtle: `select_cpu_from_kfunc()` conditionally depends on `pi_lock`, rq lock ownership, and RCU context; cross-task misuse is rejected.
  - Compatibility note: `scx_bpf_select_cpu_and()` is marked for removal in `v6.22`.
- Study notes:
  - The long comment above `scx_select_cpu_dfl()` is the best high-level description of current policy.
  - The kfunc registration blocks at the end are the binary/tooling-relevant export list for BPF consumers.
  - The file mixes policy, state tracking, and BPF ABI plumbing; reading in that order helps.

## `sources/bpf-next/kernel/sched/ext_idle.h`
- Purpose: declaration header for the idle-selection subsystem implemented in `ext_idle.c`.
- Important symbols:
  - Exported BTF id sets: `scx_kfunc_ids_idle`, `scx_kfunc_ids_select_cpu`.
  - Initialization/control hooks: `scx_idle_update_selcpu_topology()`, `scx_idle_init_masks()`, `scx_idle_enable()`, `scx_idle_disable()`, `scx_idle_init()`.
  - Default selector: `scx_select_cpu_dfl()`.
- Dependencies/integration: forward-declares `struct sched_ext_ops`; expects scheduler core code to call these during SCX enable/init and CPU-selection setup.
- Risks: header is small, but it exposes a split between internal runtime control and exported BPF kfunc metadata; callers must initialize masks and register kfuncs before relying on default selection helpers.
- Study notes: use this as the map of what `ext_idle.c` contributes to the wider sched_ext subsystem.

## `sources/bpf-next/kernel/sched/ext_internal.h`
- Purpose: main internal contract for sched_ext. It defines constants, flags, exit semantics, callback ABI (`struct sched_ext_ops`), internal runtime structures (`struct scx_sched`), event counters, queue/dispatch flags, and the task ownership state machine.
- Important symbols/configuration:
  - Layout helpers: `SCX_OP_IDX()` / `SCX_MOFF_IDX()` and `enum scx_opi` depend on function-pointer ordering inside `struct sched_ext_ops`.
  - Exit/control enums: `scx_exit_kind`, `scx_exit_code`, `scx_exit_flags`, `struct scx_exit_info`.
  - Ops flags: `enum scx_ops_flags` including `SCX_OPS_KEEP_BUILTIN_IDLE`, `SCX_OPS_ALLOW_QUEUED_WAKEUP`, `SCX_OPS_BUILTIN_IDLE_PER_NODE`, `SCX_OPS_ALWAYS_ENQ_IMMED`, and internal high-bit mask usage.
  - Public scheduler ABI: `struct sched_ext_ops` is the core BPF scheduler interface; comments document required semantics for callbacks, hotplug hooks, cgroup hooks, and data fields.
  - Runtime structures: `struct scx_sched`, per-CPU/per-node state, dispatch buffer structs, event counters.
  - Execution flags: `scx_wake_flags`, `scx_enq_flags`, `scx_deq_flags`, `scx_reenq_flags`, `scx_pick_idle_cpu_flags`, `scx_kick_flags`, `scx_tg_flags`.
  - Ownership model: `enum scx_ops_state` plus the extensive comment describing `NONE/QUEUEING/QUEUED/DISPATCHING`, QSEQ tagging, and required memory ordering.
  - Scheduler lookup helpers: `scx_locked_rq()`, `scx_bypassing()`, `scx_task_sched*()`, `scx_prog_sched()`, with `CONFIG_EXT_SUB_SCHED` altering behavior materially.
- Dependencies/integration:
  - Tied directly to core kernel scheduler internals, cgroups, BPF struct_ops, RCU, per-CPU data, kthreads, irq_work, timers, and rhashtables.
  - `struct sched_ext_ops` is the key ABI-like surface between kernel SCX core and BPF schedulers; the rest of this header defines the kernel-side runtime needed to honor it.
- Risks:
  - Struct ordering is semantically significant; comments explicitly require all op fields before data fields and certain op groups before others.
  - High bits of several flag enums are reserved for internal use; misuse by BPF or kernel call sites would corrupt semantics.
  - The state-machine section is concurrency-critical: it relies on release/acquire ordering and careful rq-lock choreography during dispatch/dequeue races.
  - `scx_prog_sched()` contains compatibility behavior for unassociated programs under sub-sched support, which can hide version-mismatch issues.
- Study notes:
  - Treat `struct sched_ext_ops` comments as the authoritative behavioral spec for scheduler authors.
  - The `scx_ops_state` block is the most important concurrency documentation in this excerpt.
  - `CONFIG_EXT_SUB_SCHED` is a major feature split: task-to-scheduler lookup and program association rules differ significantly with it enabled.
