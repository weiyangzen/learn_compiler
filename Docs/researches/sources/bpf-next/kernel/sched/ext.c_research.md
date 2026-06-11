# Research: sources/bpf-next/kernel/sched/ext.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/kernel/sched/ext.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/kernel/sched/ext.c/chunk-bcb30026c4c3-00001-of-00002_research.md` |
| 2 | 262144-289431 | `Docs/researches/chunks/sources/bpf-next/kernel/sched/ext.c/chunk-bcb30026c4c3-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-bcb30026c4c3-00001-of-00002`

## `sources/bpf-next/kernel/sched/ext.c` (chunk 1/2)

**Purpose**

Implements most of the Linux `sched_ext` core for BPF-defined scheduling. This chunk covers runtime state, dispatch queues (DSQs), task lifecycle hooks, enable/disable flows, bypass/failsafe behavior, sysfs/debug plumbing, and the BPF struct-ops / kfunc interface that lets BPF schedulers enqueue, dispatch, migrate, and manage tasks.

**Important symbols and configuration**

- Global scheduler state:
  - `scx_root`: active root `scx_sched` instance.
  - `scx_sched_all`: RCU/list of all schedulers.
  - `scx_enable_state_var`, `__scx_enabled`, `__scx_switched_all`: global enable/switch state.
  - `scx_enable_mutex`, `scx_sched_lock`, `scx_bypass_lock`, `scx_tasks_lock`: main serialization points.
- Task tracking:
  - `scx_tasks`: all tasks from fork to free, used so disable can iterate even over exiting/dead tasks.
  - `scx_task_iter_*()`: iterator abstraction over `scx_tasks` or cgroup tasks.
  - Task state machine via `scx_set_task_state()`: `NONE -> INIT -> READY -> ENABLED`.
- Dispatch queues:
  - Built-in DSQs: local, global, bypass; user DSQs via `sch->dsq_hash`.
  - `dispatch_enqueue()`, `dispatch_dequeue()`, `move_task_between_dsqs()`, `consume_dispatch_q()`.
  - FIFO vs priority-queue DSQ modes are mutually exclusive; PRIQ uses `dsq_priq` ordered by `p->scx.dsq_vtime`.
- BPF op invocation wrappers:
  - `SCX_CALL_OP*` and `SCX_CALL_OP_TASK*` preserve locked-rq context and whitelist task arguments for kfunc safety.
- Failsafe / recovery:
  - `scx_bypass()`: forces forward progress without trusting BPF logic.
  - watchdog: `scx_watchdog_workfn()`, `check_rq_for_timeouts()`, `scx_tick()`.
  - lockup handlers: `scx_rcu_cpu_stall()`, `scx_softlockup()`, `scx_hardlockup()`.
- Config-dependent paths:
  - `CONFIG_EXT_SUB_SCHED`: hierarchical sub-schedulers, `scx_sched_hash`, cgroup-to-scheduler attachment, parent/child disable propagation, `scx_bpf_sub_dispatch()`.
  - `CONFIG_EXT_GROUP_SCHED`: task-group / cgroup callbacks (`cgroup_init`, `cgroup_move`, weight/bandwidth/idle setters).
  - `CONFIG_SCHED_CORE`: `scx_prio_less()`, `core_sched_at` ordering.
  - `CONFIG_NO_HZ_FULL`: `scx_can_stop_tick()`.

**Dependencies and integration role**

- Deeply integrated with scheduler core:
  - exports `DEFINE_SCHED_CLASS(ext)` methods for enqueue/dequeue/pick/switch/tick/affinity.
  - uses `rq`, `task_struct`, `sched_class`, `activate_task()/deactivate_task()`, `resched_curr()`, `update_curr_common()`.
- Uses kernel concurrency primitives heavily:
  - raw spinlocks, RCU, per-cpu storage, `irq_work`, delayed work, kthread workers, static keys.
- Integrates with cgroups, hotplug, sysrq, PM notifications, tracepoints, and BPF verifier/struct_ops registration.
- Provides the ABI surface for BPF schedulers:
  - struct_ops registration through `bpf_sched_ext_ops`.
  - kfunc sets for enqueue/dispatch/unlocked/cpu_release contexts.
  - verifier restrictions via `bpf_scx_verifier_ops`, `bpf_scx_check_member()`, `bpf_scx_init_member()`.

**Behavioral structure**

- Enqueue path:
  - `enqueue_task_scx()` marks runnable, calls optional `ops.runnable`, then `do_enqueue_task()`.
  - `do_enqueue_task()` chooses among local/global/bypass/BPF enqueue/direct-dispatch based on online state, bypass state, task flags, and available ops.
  - Direct dispatch is staged through `direct_dispatch_task` and per-task `ddsp_*` fields.
- Dispatch path:
  - `balance_one()` calls `scx_dispatch_sched()` when local DSQ is empty or prev should not continue.
  - `ops.dispatch()` fills a per-cpu dispatch buffer; `flush_dispatch_buf()` finalizes with `finish_dispatch()`.
  - Moving into local DSQs may require rq-lock choreography and migration handling (`dispatch_to_local_dsq()`).
- Dequeue / stop / switch:
  - `ops_dequeue()` synchronizes with `QUEUEING/QUEUED/DISPATCHING` task states.
  - `dequeue_task_scx()` calls optional `stopping` / `quiescent`, updates counters, removes from DSQ.
  - `set_next_task_scx()` / `put_prev_task_scx()` bridge DSQ state with actual CPU execution.
- Enable / disable:
  - Root enable runs in RT helper thread (`scx_root_enable_workfn()`), allocates scheduler state, initializes all tasks, then switches classes.
  - Disable claims exit once (`scx_claim_exit()`), enters bypass, drains tasks, calls `ops.exit`, unlinks scheduler, frees via kobject/RCU work.
  - Sub-scheduler enable/disable mirrors this within a cgroup subtree.

**Risks and invariants**

- Concurrency is the main risk surface:
  - many paths rely on precise ordering between `p->scx.ops_state`, `SCX_TASK_IN_CUSTODY`, `holding_cpu`, and rq/DSQ locks.
  - comments explicitly document release/acquire and `smp_mb()` pairings; those are critical to correctness.
- DSQ invariants are strict:
  - a DSQ cannot mix FIFO and PRIQ usage.
  - built-in DSQs reject PRIQ/vtime insertion.
  - local DSQ moves often require rq lock transfer or fallback to global DSQ.
- Bypass is safety-critical:
  - used for disable, PM transitions, and recovery from bad BPF behavior.
  - implementation assumes requeueing every runnable task is enough to restore progress.
- Task lifecycle is subtle:
  - dead tasks may still receive scheduler callbacks; `task_dead_and_done()` is used to short-circuit.
  - sub-scheduler transitions use `SCX_TASK_SUB_INIT` to handle tasks initialized for both parent and child during handoff.
- API misuse from BPF is guarded but still a failure path:
  - invalid CPU IDs, DSQ IDs, bogus errno returns, direct writes to deprecated fields, recursion in sub-dispatch all cause `scx_error()` and eventual disable.

**Study notes**

- Best entry points for understanding flow:
  - `enqueue_task_scx() -> do_enqueue_task() -> dispatch_enqueue()`
  - `balance_one() -> scx_dispatch_sched() -> finish_dispatch()`
  - `dequeue_task_scx()`
  - `scx_root_enable_workfn()` and `scx_root_disable()`
  - `scx_bpf_dsq_insert___v2()`, `scx_bpf_dsq_move_to_local___v2()`, `scx_bpf_create_dsq()`
- The file is heavily comment-driven; many comments define the actual invariants.
- This chunk ends in the middle of the kfunc section (`scx_bpf_dsq_reenq` comment/function not fully visible), so any notes about later helper coverage should wait for chunk 2.

### Chunk 2: `chunk-bcb30026c4c3-00002-of-00002`

## `sources/bpf-next/kernel/sched/ext.c`

Partial view of Linux `sched_ext` BPF scheduler extension implementation, focused on exported SCX kfuncs, BTF kfunc registration, verifier filtering, and late init.

Purpose: exposes kernel scheduler-extension services to BPF schedulers through `__bpf_kfunc` APIs. This chunk covers DSQ re-enqueueing, formatted BPF scheduler exit/error/dump messages, CPU performance controls, topology helpers, task/rq inspection helpers, event aggregation, cgroup lookup, verifier-time kfunc access control, and `scx_init()` registration.

Important symbols and behavior:
- `scx_bpf_dsq_reenq()` validates `SCX_REENQ` flags, defaults empty filters to `SCX_REENQ_ANY`, resolves a DSQ via `find_dsq_for_dispatch()`, and schedules async re-enqueue.
- `scx_bpf_reenqueue_local___v2()` is a compatibility wrapper around `scx_bpf_dsq_reenq(SCX_DSQ_LOCAL, 0, aux)`.
- `__bstr_format()` / `bstr_format()` safely copy BPF-provided format data, prepare BPF printf args, format into scheduler-owned buffers, and report errors through `scx_error()`.
- `scx_bpf_exit_bstr()` and `scx_bpf_error_bstr()` format BPF messages under `scx_exit_bstr_buf_lock` and call `scx_exit()`.
- `scx_bpf_dump_bstr()` appends formatted scheduler dump text into `scx_dump_data`, enforces dump CPU locality, and flushes on newline or buffer overflow.
- `scx_bpf_cpuperf_cap()`, `scx_bpf_cpuperf_cur()`, and `scx_bpf_cpuperf_set()` expose CPU capacity/frequency scaling and schedutil target control.
- `scx_bpf_nr_node_ids()`, `scx_bpf_nr_cpu_ids()`, cpumask getters/putter, task CPU/running helpers, `scx_bpf_locked_rq()`, `scx_bpf_cpu_curr()`, and `scx_bpf_now()` provide scheduler observability primitives.
- `scx_bpf_events()` aggregates per-CPU `scx_event_stats` into a caller buffer, copying only `min(events__sz, sizeof(*events))` for BPF/kernel struct-size compatibility.
- `scx_bpf_task_cgroup()` is conditional on `CONFIG_CGROUP_SCHED`; it returns an acquired cgroup ref, using `p->sched_task_group` rather than `p->cgroups`.

Dependencies and integration:
- Heavily depends on scheduler internals: `rq`, `task_struct`, `cpu_rq()`, rq locking, `sched_clock_cpu()`, `cpufreq_update_util()`, per-CPU SCX state, and RCU/preemption guards.
- Uses BPF infrastructure: `__bpf_kfunc`, `BTF_ID_FLAGS`, `btf_kfunc_id_set`, verifier kfunc flags such as `KF_IMPLICIT_ARGS`, `KF_RCU`, `KF_ACQUIRE`, `KF_RELEASE`, `KF_RET_NULL`, and iterator flags.
- `scx_kfunc_context_filter()` is the key verifier integration point. It checks which SCX kfunc set contains a call and permits it based on BPF program type and, for SCX struct_ops, the attached operation’s allow flags.
- `scx_init()` registers kfunc sets for `STRUCT_OPS`, `TRACING`, and `SYSCALL`, initializes idle tracking, registers `bpf_sched_ext_ops`, installs a PM notifier, and creates `/sys/kernel/sched_ext`.

Configuration-sensitive code:
- `CONFIG_CGROUP_SCHED` gates `scx_bpf_task_cgroup()`.
- `CONFIG_EXT_GROUP_SCHED` adds unlocked kfunc permissions for cgroup-related SCX ops in `scx_kf_allow_flags[]`.

Risks and sharp edges:
- Many helpers depend on correct lock/RCU/preemption context; misuse is guarded partly by verifier flags and runtime `scx_error()` checks.
- `scx_bpf_cpuperf_set()` avoids ABBA deadlocks by rejecting remote CPU updates while another rq lock is held.
- `scx_bpf_cpu_rq()` is explicitly deprecated because exposing raw remote rq access is unsafe; callers should use `scx_bpf_locked_rq()` or `scx_bpf_cpu_curr()`.
- `scx_bpf_dump_bstr()` can truncate unexpected multi-line patterns if callers repeatedly emit embedded newlines before line ends.
- BPF-provided buffer sizes are treated defensively in `scx_bpf_events()`, but callers compiled against mismatched `vmlinux.h` may still observe partial stats.

Study notes:
- Read `scx_kfunc_context_filter()` together with all `BTF_KFUNCS_START(...)` groups earlier in the file; the visible `any` set is only one category.
- The verifier model separates globally callable kfuncs (`in_any`, `in_idle`) from context-sensitive ones controlled by `scx_kf_allow_flags[]`.
- `aux` is the bridge from an implicit BPF argument to the active `struct scx_sched` via `scx_prog_sched(aux)`.
- The initialization order matters: kfunc registration happens at `__initcall(scx_init)` because BTF kfunc registration needs more of the system initialized than scheduler class setup provides.
