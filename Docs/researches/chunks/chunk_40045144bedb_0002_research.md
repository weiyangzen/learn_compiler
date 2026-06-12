# Chunk Research: chunk_40045144bedb_0002

Source path: `sources/linux/kernel/sched/ext.c`
Line range: 8987-9953

## Scope

This chunk covers the final part of `kernel/sched/ext.c`. It exposes many `sched_ext` BPF kfuncs, registers their BTF IDs, defines verifier-time kfunc context filtering, and performs late init for the scheduler extension subsystem. The visible kfunc surface includes DSQ iteration and peeking, asynchronous DSQ re-enqueue, formatted BPF exit/error/dump strings, CPU performance helpers, topology/cpumask helpers, task/rq accessors, a fast SCX clock, event aggregation, and an optional cgroup accessor.

The chunk starts inside the kernel-doc comment for `bpf_iter_scx_dsq_new()` and ends at `__initcall(scx_init)`.

## APIs And Entry Points

DSQ iterator and DSQ helpers:

- `bpf_iter_scx_dsq_new(struct bpf_iter_scx_dsq *it, u64 dsq_id, u64 flags, const struct bpf_prog_aux *aux)` initializes a BPF iterator over a user DSQ. It validates iterator layout assumptions with `BUILD_BUG_ON()`, clears `kit->dsq` for safe unconditional `next()`/`destroy()` callbacks, resolves the current `struct scx_sched` through `scx_prog_sched(aux)`, rejects non-user iterator flags, finds the target user DSQ, and initializes an internal cursor.
- `bpf_iter_scx_dsq_next(struct bpf_iter_scx_dsq *it)` returns the next queued task from the iterator's DSQ, or `NULL` if initialization failed. It holds `kit->dsq->lock` while advancing `nldsq_cursor_next_task()`.
- `bpf_iter_scx_dsq_destroy(struct bpf_iter_scx_dsq *it)` removes the cursor node from the DSQ list under the DSQ lock if the cursor was linked, then clears `kit->dsq`.
- `scx_bpf_dsq_peek(u64 dsq_id, const struct bpf_prog_aux *aux)` locklessly returns `dsq->first_task` for a user DSQ through `rcu_dereference()`. Built-in DSQs and missing user DSQs are treated as scheduler errors and return `NULL`.
- `scx_bpf_dsq_reenq(u64 dsq_id, u64 reenq_flags, const struct bpf_prog_aux *aux)` schedules asynchronous re-enqueue of tasks from a local or user DSQ. It validates `SCX_REENQ_*` flags, defaults an empty filter mask to `SCX_REENQ_ANY`, resolves the DSQ via `find_dsq_for_dispatch()`, and calls `schedule_dsq_reenq()`.
- `scx_bpf_reenqueue_local___v2(const struct bpf_prog_aux *aux)` is a compatibility wrapper for `scx_bpf_dsq_reenq(SCX_DSQ_LOCAL, 0, aux)`.

Formatted string and exit/dump helpers:

- `__bstr_format()` is the internal formatter shared by BPF exit/error/dump helpers. It validates BPF vararg size/alignment, copies packed arguments with `copy_from_kernel_nofault()`, prepares binary printf data with `bpf_bprintf_prepare()`, emits into a bounded buffer with `bstr_printf()`, and reports errors through `scx_error()`.
- `bstr_format()` adapts `__bstr_format()` to a `struct scx_bstr_buf`.
- `scx_bpf_exit_bstr()` formats a message and calls `scx_exit(..., SCX_EXIT_UNREG_BPF, exit_code, ...)`, letting a BPF scheduler request graceful unregistration.
- `scx_bpf_error_bstr()` formats a message and calls `scx_exit(..., SCX_EXIT_ERROR_BPF, 0, ...)`, marking a fatal BPF scheduler error.
- `scx_bpf_dump_bstr()` appends formatted BPF-provided text to the active dump line buffer and flushes through `ops_dump_flush()` on newline or buffer exhaustion. It rejects calls from CPUs other than `scx_dump_data.cpu`.

CPU, topology, task, rq, clock, event, and cgroup kfuncs:

- `scx_bpf_cpuperf_cap()` and `scx_bpf_cpuperf_cur()` return architecture-provided relative CPU capacity/frequency for valid SCX CPUs, defaulting to `SCX_CPUPERF_ONE` when no scheduler or invalid CPU is visible.
- `scx_bpf_cpuperf_set()` validates the target performance value, optionally locks the target rq when no rq is already locked by SCX, updates `rq->scx.cpuperf_target`, and calls `cpufreq_update_util()`. If SCX already holds an rq lock, the target must be that same rq to avoid lock ordering problems.
- `scx_bpf_nr_node_ids()` and `scx_bpf_nr_cpu_ids()` expose `nr_node_ids` and `nr_cpu_ids`.
- `scx_bpf_get_possible_cpumask()` and `scx_bpf_get_online_cpumask()` return trusted global cpumask pointers; `scx_bpf_put_cpumask()` is intentionally empty and exists for BPF acquire/release semantics.
- `scx_bpf_task_running()` tests whether `task_rq(p)->curr == p`; `scx_bpf_task_cpu()` returns `task_cpu(p)`.
- `scx_bpf_cpu_rq()` returns `cpu_rq(cpu)` for a valid CPU but emits a one-time deprecation warning on the scheduler, steering users to `scx_bpf_locked_rq()` or `scx_bpf_cpu_curr()`.
- `scx_bpf_locked_rq()` returns the rq currently locked by SCX, or emits an error and returns `NULL`.
- `scx_bpf_cpu_curr()` returns `rcu_dereference(cpu_rq(cpu)->curr)` for a valid CPU.
- `scx_bpf_now()` disables preemption, reads the current rq, and returns either cached `rq->scx.clock` when `SCX_RQ_CLK_VALID` is set or a fresh `sched_clock_cpu(cpu_of(rq))`.
- `scx_read_events()` aggregates selected per-CPU `struct scx_event_stats` counters from `sch->pcpu`.
- `scx_bpf_events()` snapshots system-wide SCX event stats under RCU, zero-fills when no root scheduler exists, clamps the BPF-provided output size to `sizeof(*events)`, and copies the result.
- Under `CONFIG_CGROUP_SCHED`, `scx_bpf_task_cgroup()` returns a referenced cgroup for a task's scheduler-visible `sched_task_group`, falling back to the default root cgroup if no scheduler exists or the task argument is not valid for the current SCX operation.

Registration and verifier hooks:

- `scx_kfunc_ids_any` lists generally callable kfuncs and their verifier flags, including implicit-argument, RCU, iterator, nullable-return, acquire, and release annotations.
- `scx_kfunc_set_any` binds that BTF ID set to `THIS_MODULE` and `scx_kfunc_context_filter`.
- `enum scx_kf_allow_flags` defines context-sensitive kfunc categories: unlocked, CPU-release, dispatch, enqueue, and select-CPU.
- `scx_kf_allow_flags[]` maps `struct sched_ext_ops` member offsets to allowed context-sensitive groups.
- `scx_kfunc_context_filter(const struct bpf_prog *prog, u32 kfunc_id)` is the verifier-time gate for SCX kfuncs.
- `scx_init()` registers kfunc sets for struct_ops, tracing, and syscall program types, initializes idle tracking, registers `bpf_sched_ext_ops`, registers the PM notifier, creates `/sys/kernel/sched_ext`, and creates the global sysfs attribute group.

## Control Flow

The DSQ iterator path is a three-call BPF iterator lifecycle. `new()` always clears the internal DSQ pointer before validation because BPF iterator `next()` and `destroy()` may be invoked even after `new()` returns an error. Successful initialization stores a DSQ pointer and a cursor configured with user flags. `next()` short-circuits if no DSQ exists; otherwise it locks the DSQ and advances the non-local DSQ cursor. `destroy()` similarly tolerates failed initialization and only unlinks the cursor if it is still present on a list.

DSQ peek and re-enqueue are separate paths. `scx_bpf_dsq_peek()` only allows custom user DSQs and intentionally performs a lockless snapshot read of the first task. `scx_bpf_dsq_reenq()` runs with preemption guarded, validates user flags, normalizes default filters, resolves built-in local or user DSQs through the dispatch lookup path, and defers actual re-enqueue to the scheduler's asynchronous reenq machinery.

The BPF string path is centralized. Exit and error helpers take `scx_exit_bstr_buf_lock`, resolve the scheduler, format into the shared exit buffer, and call `scx_exit()` with different exit kinds. The dump helper instead uses `scx_dump_data`, requires execution on the dump CPU, appends to an in-progress line buffer, and flushes on newline or full buffer.

CPU performance setters branch on current lock state. With no SCX rq lock held, `scx_bpf_cpuperf_set()` takes the target rq lock and updates the rq clock first. With an SCX rq lock already held, it refuses to operate on a different rq and updates the already-locked rq directly.

`scx_kfunc_context_filter()` first classifies a kfunc ID by membership in all SCX BTF sets it knows about, including sets defined outside this chunk. Non-SCX kfuncs are allowed. Syscall programs are allowed to call unlocked, select-CPU, idle, and "any" kfuncs. Non-struct-ops programs are otherwise limited to "any" and idle kfuncs. Struct-ops programs pass through during an early verifier phase before `prog->aux->st_ops` is set, are rejected if attached to non-SCX struct_ops, and finally are checked against `scx_kf_allow_flags[SCX_MOFF_IDX(moff)]` for the specific `sched_ext_ops` callback.

`scx_init()` is a linear initcall sequence with fail-fast returns. A failure in any kfunc registration, idle initialization, struct_ops registration, PM notifier registration, kset creation, or sysfs group creation aborts initialization and reports a `sched_ext:` error.

## State And Data Effects

- DSQ iterator state lives in the BPF-visible `struct bpf_iter_scx_dsq` storage reinterpreted as `struct bpf_iter_scx_dsq_kern`. It stores a DSQ pointer and cursor node; `destroy()` cleans up linked cursor state.
- `scx_bpf_dsq_peek()` reads `dsq->first_task` without locking. The returned pointer is a snapshot and may be stale by the time later DSQ operations run.
- `scx_bpf_dsq_reenq()` may schedule asynchronous movement/re-enqueue work for a DSQ through `schedule_dsq_reenq()`, but the actual queue mutations occur in helpers outside this chunk.
- `scx_exit_bstr_buf` is a global shared formatting buffer protected by `scx_exit_bstr_buf_lock` for exit/error BPF messages.
- `scx_dump_data.cursor` and `scx_dump_data.buf` are mutated by `scx_bpf_dump_bstr()` as dump text accumulates.
- `rq->scx.cpuperf_target` is updated by `scx_bpf_cpuperf_set()`, and `cpufreq_update_util()` is invoked to notify schedutil/cpufreq.
- `sch->warned_deprecated_rq` is set by `scx_bpf_cpu_rq()` after printing its one-time deprecation warning.
- `scx_bpf_events()` reads `scx_root` under RCU and copies an aggregate event snapshot into BPF-provided memory, clamped for ABI version skew.
- `scx_bpf_task_cgroup()` increments the returned cgroup reference with `cgroup_get()`.
- `scx_init()` mutates global kernel registration state: BTF kfunc registries, idle tracking, BPF struct_ops registry, PM notifier chain, and the `/sys/kernel/sched_ext` kset/sysfs group.

## Dependencies

- Earlier code in `ext.c` defines `scx_prog_sched()`, `find_user_dsq()`, `find_dsq_for_dispatch()`, `schedule_dsq_reenq()`, `scx_locked_rq()`, `scx_error()`, `scx_exit()`, `ops_cpu_valid()`, `ops_dump_flush()`, `dump_line()`, `destroy_dsq()`, and many BTF kfunc sets referenced by this chunk.
- Earlier DSQ cursor helpers such as `INIT_DSQ_LIST_CURSOR`, `nldsq_cursor_next_task()`, and `struct bpf_iter_scx_dsq_kern` define iterator correctness and lock/list invariants.
- `struct scx_bstr_buf`, `scx_exit_bstr_buf_lock`, `scx_dump_data`, `scx_kset`, `scx_global_attr_group`, `bpf_sched_ext_ops`, and `scx_pm_notifier` are declared earlier in the file.
- `sources/linux/kernel/sched/ext_internal.h` defines `SCX_OP_IDX()` and `SCX_MOFF_IDX()`, and owns core SCX structs including `struct scx_event_stats` and per-CPU scheduler state.
- `sources/linux/kernel/sched/ext_idle.c` defines and registers the idle/select-CPU kfunc sets referenced by `scx_kfunc_context_filter()` and called from `scx_init()` through `scx_idle_init()`.
- Linux BPF/BTF infrastructure provides `__bpf_kfunc`, `BTF_KFUNCS_START`, `BTF_ID_FLAGS`, `register_btf_kfunc_id_set()`, `register_bpf_struct_ops()`, kfunc verifier flags, and `struct bpf_prog_aux` fields used for struct-ops context filtering.
- Scheduler core and architecture/cpufreq APIs provide `this_rq()`, `cpu_rq()`, rq locking, `update_rq_clock()`, `arch_scale_cpu_capacity()`, `arch_scale_freq_capacity()`, `cpufreq_update_util()`, and `sched_clock_cpu()`.
- Cgroup support is conditional on `CONFIG_CGROUP_SCHED`; extended cgroup op entries in the kfunc allow table are conditional on `CONFIG_EXT_GROUP_SCHED`.

## Risks And Invariants

- `bpf_iter_scx_dsq_new()` relies on the kernel-private iterator structure fitting inside and matching the alignment of the BPF-visible iterator object. The compile-time assertions are the visible guard for this ABI.
- Iterator cleanup must remain idempotent for failed `new()` calls; clearing `kit->dsq` before all validation is essential because BPF iterator callbacks are still invoked after errors.
- DSQ iterator and destroy operations synchronize cursor list mutation with `dsq->lock`. The lockless peek helper intentionally does not provide this guarantee.
- `scx_bpf_dsq_peek()` reports built-in DSQ and missing-DSQ use as SCX scheduler errors, not just ordinary `NULL` misses. BPF callers must treat `NULL` as both "empty" and "error" as documented.
- `scx_bpf_dsq_reenq()` depends on `find_dsq_for_dispatch()` and `schedule_dsq_reenq()` handling unsupported DSQ IDs or `NULL` DSQs correctly; the chunk does not locally check the returned DSQ pointer.
- The formatted string helpers run in sensitive scheduler paths. `__bstr_format()` validates vararg size and uses nofault copying, but bad format strings or pointers still turn into scheduler errors and may initiate exit paths.
- `scx_bpf_dump_bstr()` is tied to global `scx_dump_data` state and the dump CPU. Calling from the wrong context is fatal to the BPF scheduler via `scx_error()`.
- `scx_bpf_cpuperf_set()` protects against ABBA deadlocks by rejecting a remote target when an rq lock is already held. Any future change to SCX locked-rq tracking must preserve this invariant.
- `scx_bpf_get_possible_cpumask()` and `scx_bpf_get_online_cpumask()` expose global masks with synthetic acquire/release semantics; `scx_bpf_put_cpumask()` must remain paired with BTF `KF_RELEASE` even though it does no runtime release.
- `scx_bpf_cpu_rq()` returns a raw rq pointer and is explicitly deprecated because remote rq fields can be unsafe. The warning is stored per scheduler and is not synchronized beyond the simple boolean write.
- `scx_bpf_now()` only promises monotonic non-decreasing behavior on the same CPU; cross-CPU comparisons can go backward.
- `scx_bpf_events()` intentionally supports ABI skew by copying only the smaller of the BPF-provided size and kernel struct size. New fields not listed in `scx_read_events()` will silently remain absent from aggregation until that helper is updated.
- `scx_kfunc_context_filter()` indexes `scx_kf_allow_flags[]` by a struct member offset-derived index. Correctness depends on `struct sched_ext_ops` callback layout matching `SCX_OP_IDX()`/`SCX_MOFF_IDX()` assumptions and the allow table covering every op that should expose context-sensitive kfuncs.
- `scx_init()` has no cleanup for registrations completed before a later init failure within this visible chunk. Whether initcall failure after partial global registration is acceptable or cleaned elsewhere is not visible here.

## Unresolved Cross-Chunk References

- The beginning of the `bpf_iter_scx_dsq_new()` kernel-doc comment and all preceding kfuncs in the "any" set, including `scx_bpf_task_set_slice()`, `scx_bpf_task_set_dsq_vtime()`, `scx_bpf_kick_cpu()`, `scx_bpf_dsq_nr_queued()`, and `scx_bpf_destroy_dsq()`, are outside this range.
- DSQ internals, including user DSQ lookup, built-in DSQ resolution, cursor list traversal, cursor-loss handling, and asynchronous re-enqueue implementation, are defined earlier in `ext.c`.
- The older `scx_bpf_reenqueue_local()` kfunc is defined earlier and registered in the CPU-release kfunc set; this chunk only exposes the newer `___v2` wrapper in the "any" set.
- `scx_kfunc_ids_unlocked`, `scx_kfunc_ids_select_cpu`, `scx_kfunc_ids_enqueue_dispatch`, `scx_kfunc_ids_dispatch`, and `scx_kfunc_ids_cpu_release` are defined before this chunk. `scx_kfunc_ids_idle` and its select-CPU companion are defined in `ext_idle.c`.
- `ops_dump_flush()`, `dump_line()`, and the broader dump call chain decide how accumulated BPF dump text is emitted and are outside this chunk.
- `scx_read_events()` lists event fields but not their production sites; event increments and sysfs/dump consumers are in earlier scheduling, bypass, and debug code.
- `register_btf_kfunc_id_set()` and `register_bpf_struct_ops()` behavior, including duplicate registration, filter deduplication, and verifier re-check sequencing, lives in the BPF core outside this file.
- The sysfs attribute definitions behind `scx_global_attr_group` and PM handling behind `scx_pm_notifier` are earlier in `ext.c`; this chunk only wires them into init.
