# Research: sources/bpf-next/kernel/sched/ext_internal.h

Source group: `group-003933-1be54b3e3075`
Grouped report: `Docs/researches/groups/group-003933-1be54b3e3075_research.md`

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
