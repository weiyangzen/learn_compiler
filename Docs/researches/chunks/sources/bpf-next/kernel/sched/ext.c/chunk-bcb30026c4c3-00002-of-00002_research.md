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
