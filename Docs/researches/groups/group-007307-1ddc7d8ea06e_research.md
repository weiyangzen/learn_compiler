## `sources/lttng-modules/src/lttng-bytecode.c`
- Purpose: links filter/capture bytecode programs to concrete event layouts and static contexts, then validates/specializes runtimes before attaching them to an event/enabler instance.
- Important symbols: `opnames[]`/`lttng_bytecode_print_op()`, relocation helpers `apply_field_reloc()` and `apply_context_reloc()`, `link_bytecode()`, `lttng_enabler_link_bytecode()`, `lttng_bytecode_sync_state()`, `lttng_free_event_filter_runtime()`.
- Dependencies/integration: consumes `lttng_kernel_event_desc` field metadata, global `lttng_static_ctx`, validator/specializer/interpreter hooks from `lttng-bytecode.h`, and list ordering by `bc.seqnum`.
- Risks/study notes: relocation only supports scalar/string/bytewise array/sequence fields and rejects struct/variant; field offsets are synthesized as a packed runtime layout rather than C struct offsets; link failures still insert a runtime node but route execution to `lttng_bytecode_interpret_error`.

## `sources/lttng-modules/src/lttng-calibrate.c`
- Purpose: minimal ABI entry point for probe calibration; currently only exercises a noinline empty kretprobe target.
- Important symbols: `lttng_calibrate_kretprobe()`, `lttng_calibrate()`, `LTTNG_KERNEL_ABI_CALIBRATE_KRETPROBE`.
- Dependencies/integration: tied to userspace ABI struct `lttng_kernel_abi_calibrate`; returns `-EINVAL` for unsupported calibration types.
- Risks/study notes: this file is intentionally tiny; actual calibration semantics live elsewhere in the probe machinery.

## `sources/lttng-modules/src/lttng-clock.c`
- Purpose: manages registration and lifetime of an optional trace-clock plugin module.
- Important symbols: exported global `lttng_trace_clock`, mutex-protected `lttng_clock_register_plugin()`, `lttng_clock_unregister_plugin()`, `lttng_clock_ref()`, `lttng_clock_unref()`.
- Dependencies/integration: uses module refcounting via `try_module_get()`/`module_put()` and `WRITE_ONCE` publication of the active clock implementation.
- Risks/study notes: only one plugin can exist and it cannot be swapped while `clock_used` is nonzero; failed `try_module_get()` forcibly clears the plugin pointer, which avoids dangling use but drops the clock.

## `sources/lttng-modules/src/lttng-context-callstack-legacy-impl.h`
- Purpose: legacy per-CPU callstack context implementation for kernels/architectures without common stackwalk infrastructure.
- Important symbols: `struct lttng_cs_dispatch`, `cs_types[]` with late-bound `save_stack_trace`/`save_stack_trace_user`, `stack_trace_context()`, `lttng_callstack_*_{get_size,record}`.
- Dependencies/integration: relies on `kallsyms_lookup_funcptr`, per-CPU storage sized by `RING_BUFFER_MAX_NESTING`, ring-buffer nesting state, and `wrapper_irq_ibt_*()` around stack capture.
- Risks/study notes: assumes preemption is disabled across size+record; guards against recursive user-callstack capture with `callstack_user_nesting`; arrays/sequences write a trailing `ULONG_MAX` only when truncated.

## `sources/lttng-modules/src/lttng-context-callstack-stackwalk-impl.h`
- Purpose: newer callstack context backend for `CONFIG_ARCH_STACKWALK` kernels using `stack_trace_save` / `stack_trace_save_user`.
- Important symbols: function pointers `save_func_kernel`/`save_func_user`, mode-specific `init_type*()`, `struct lttng_stack_trace`, `lttng_callstack_*` size/record helpers.
- Dependencies/integration: same ring-buffer nesting and per-CPU model as the legacy version, but stores only `{entries,nr_entries}` and gets counts directly from stackwalk helpers.
- Risks/study notes: `lttng_cs_set_init()` is empty because no embedded `struct stack_trace` needs setup; truncation marker semantics differ slightly from legacy code because full arrays imply incompleteness.

## `sources/lttng-modules/src/lttng-context-callstack.c`
- Purpose: exposes callstack contexts as two event fields each: a length field plus a sequence field for kernel or user stacks.
- Important symbols: `field_data_create/free`, static `event_fields_kernel`/`event_fields_user`, `__lttng_add_callstack_generic()`, exported `lttng_add_callstack_to_ctx()`.
- Dependencies/integration: selects legacy vs stackwalk backend with `CONFIG_ARCH_STACKWALK`; appends two coordinated context fields sharing one `field_data` allocation and destroy hook.
- Risks/study notes: user callstack support is x86-only in this file; append error handling is careful to remove the first field if the second append fails.

## `sources/lttng-modules/src/lttng-context-cgroup-ns.c`
- Purpose: adds current task cgroup namespace inode number as context when supported.
- Important symbols: `cgroup_ns_get_size`, `cgroup_ns_record`, `cgroup_ns_get_value`, static `ctx_field`, `lttng_add_cgroup_ns_to_ctx()`.
- Dependencies/integration: compiled only with `CONFIG_CGROUPS` and specific kernel-version checks; reads `current->nsproxy->cgroup_ns->ns.inum`.
- Risks/study notes: tolerates `current->nsproxy == NULL` by recording `0`; follows the recurring LTTng context pattern of duplicate-check, append, `wrapper_vmalloc_sync_mappings()`.

## `sources/lttng-modules/src/lttng-context-cpu-id.c`
- Purpose: records the CPU that reserved the event buffer slot.
- Important symbols: `cpu_id_record()` uses `ctx->priv.reserve_cpu`; `cpu_id_get_value()` uses `smp_processor_id()`.
- Dependencies/integration: standard static context-field registration; integer CTF type is `int`.
- Risks/study notes: record path intentionally prefers the reserved CPU from ring-buffer context rather than recomputing it.

## `sources/lttng-modules/src/lttng-context-egid.c`
- Purpose: exports effective group ID in the initial user namespace.
- Important symbols: `egid_record`, `egid_get_value`, `from_kgid_munged(&init_user_ns, current_egid())`.
- Dependencies/integration: uses kernel cred helpers plus static context registration.
- Risks/study notes: this is the host-namespace form; compare with `vegid` for current-namespace translation.

## `sources/lttng-modules/src/lttng-context-euid.c`
- Purpose: exports effective user ID in the initial user namespace.
- Important symbols: `euid_record`, `euid_get_value`, `from_kuid_munged(&init_user_ns, current_euid())`.
- Dependencies/integration: mirrors the egid/uid context pattern.
- Risks/study notes: host-namespace translation is fixed to `init_user_ns`; namespaced variant lives in `veuid`.

## `sources/lttng-modules/src/lttng-context-gid.c`
- Purpose: exports real group ID in the initial user namespace.
- Important symbols: `gid_record`, `gid_get_value`, `current_gid()`.
- Dependencies/integration: standard context append path and `gid_t` field typing.
- Risks/study notes: nearly identical to egid/sgid family; differences are semantic source credential only.

## `sources/lttng-modules/src/lttng-context-hostname.c`
- Purpose: records the UTS nodename as a fixed-size text array.
- Important symbols: `LTTNG_HOSTNAME_CTX_LEN`, `hostname_record`, `hostname_get_value`.
- Dependencies/integration: reads `current->nsproxy->uts_ns->name.nodename`; field type is `array_text`, not sequence/string.
- Risks/study notes: on missing `nsproxy`, record path writes zero-filled bytes while get-value returns `""`; fixed-length encoding may include trailing NUL/padding.

## `sources/lttng-modules/src/lttng-context-interruptible.c`
- Purpose: exposes `probe_ctx->interruptible` as an `int8_t` context field.
- Important symbols: `interruptible_record`, `interruptible_get_value`, static field name `"interruptible"`.
- Dependencies/integration: depends on `lttng_kernel_probe_ctx` being populated by the instrumentation path.
- Risks/study notes: value `-1` is documented here as “unknown”, so consumers should not treat it as boolean-only.

## `sources/lttng-modules/src/lttng-context-ipc-ns.c`
- Purpose: records IPC namespace inode number.
- Important symbols: `ipc_ns_record`, `ipc_ns_get_value`, `current->nsproxy->ipc_ns->ns.inum`.
- Dependencies/integration: compiled only under `CONFIG_IPC_NS`.
- Risks/study notes: same null-`nsproxy` fallback-to-zero behavior as other namespace contexts.

## `sources/lttng-modules/src/lttng-context-migratable.c`
- Purpose: reports whether the current task is migratable (`!current->migrate_disable`).
- Important symbols: `migratable_record`, `migratable_get_value`.
- Dependencies/integration: emits `uint8_t`; registered through the common context append path.
- Risks/study notes: this is a snapshot of task state, not a scheduler guarantee for the whole event processing window.

## `sources/lttng-modules/src/lttng-context-mnt-ns.c`
- Purpose: records mount namespace inode number.
- Important symbols: `mnt_ns_record`, `mnt_ns_get_value`, `current->nsproxy->mnt_ns->ns.inum`.
- Dependencies/integration: omitted when `LTTNG_MNT_NS_MISSING_HEADER` is defined; includes internal kernel header `<../fs/mount.h>`.
- Risks/study notes: dependency on non-exported kernel internals explains the compile-time guard and portability sensitivity.

## `sources/lttng-modules/src/lttng-context-need-reschedule.c`
- Purpose: records the task’s reschedule-needed flag.
- Important symbols: `need_reschedule_record`, `need_reschedule_get_value`, `test_tsk_need_resched(current)`.
- Dependencies/integration: standard `uint8_t` context.
- Risks/study notes: file contains a harmless double semicolon in `get_value`; semantics are point-in-time and scheduler-racy by nature.

## `sources/lttng-modules/src/lttng-context-net-ns.c`
- Purpose: records network namespace inode number.
- Important symbols: `net_ns_record`, `net_ns_get_value`, `current->nsproxy->net_ns->ns.inum`.
- Dependencies/integration: built only under `CONFIG_NET_NS`.
- Risks/study notes: same namespace-access assumption as peers: current task namespace pointers may be dereferenced directly.

## `sources/lttng-modules/src/lttng-context-nice.c`
- Purpose: records `task_nice(current)`.
- Important symbols: `nice_record`, `nice_get_value`.
- Dependencies/integration: integer context field appended into channel/event/static contexts.
- Risks/study notes: straightforward, but note it records Linux nice value rather than scheduler priority.

## `sources/lttng-modules/src/lttng-context-perf-counters.c`
- Purpose: integrates perf kernel counters as LTTng context fields, including per-CPU event creation and teardown.
- Important symbols: `perf_counter_record`, `lttng_add_perf_counter_to_ctx()`, destroy hook `lttng_destroy_perf_counter_ctx_field()`, CPU hotplug handlers (`cpuhp` or legacy notifier path).
- Dependencies/integration: allocates dynamic `event_field`, `perf_event_attr`, per-CPU `struct perf_event *` array, and hooks counter lifetime to CPU online/offline handling.
- Risks/study notes: creation path is version-split at kernel 4.10; records `0` before a counter exists or on perf error; append failure must unwind both perf objects and CPU-hotplug registrations carefully.

## `sources/lttng-modules/src/lttng-context-pid-ns.c`
- Purpose: records active PID namespace inode number.
- Important symbols: `pid_ns_record`, `pid_ns_get_value`, `task_active_pid_ns(current)`.
- Dependencies/integration: compiled only under `CONFIG_PID_NS`.
- Risks/study notes: unlike other namespace contexts it does not use `nsproxy`, because PID namespace semantics differ for current vs child namespace selection.

## `sources/lttng-modules/src/lttng-context-pid.c`
- Purpose: records thread-group ID (`task_tgid_nr(current)`), i.e. process ID in host namespace.
- Important symbols: `pid_record`, `pid_get_value`.
- Dependencies/integration: typed as `pid_t`.
- Risks/study notes: compare with `tid`, `vpid`, and `vtid` to avoid confusing host-vs-virtual and process-vs-thread semantics.

## `sources/lttng-modules/src/lttng-context-ppid.c`
- Purpose: records parent process TGID.
- Important symbols: `ppid_record`, `ppid_get_value`, `task_tgid_nr(current->real_parent)` under `rcu_read_lock()`.
- Dependencies/integration: requires RCU protection around `real_parent`.
- Risks/study notes: comment explicitly calls out future recursion problems if RCU itself becomes instrumented; current implementation is correct but tracing-sensitive.

## `sources/lttng-modules/src/lttng-context-preemptible.c`
- Purpose: exposes whether execution is preemptible at the instrumentation point.
- Important symbols: `LTTNG_PREEMPT_DISABLE_NESTING`, `preemptible_record`, `preemptible_get_value`, `preempt_count()`.
- Dependencies/integration: encodes LTTng-specific expectation that tracing contributes two levels of preempt disable nesting.
- Risks/study notes: `WARN_ON_ONCE` documents this invariant; if internals change, semantics here may silently drift.

## `sources/lttng-modules/src/lttng-context-prio.c`
- Purpose: records scheduler priority normalized as `p->prio - MAX_RT_PRIO`.
- Important symbols: local wrapper `wrapper_task_prio()`, `prio_record`, `prio_get_value`.
- Dependencies/integration: small compatibility shim instead of using a kernel helper directly.
- Risks/study notes: comment anchors the assumption to kernel v3.0+ behavior; this is not the same value as nice.

## `sources/lttng-modules/src/lttng-context-procname.c`
- Purpose: records `current->comm` as a fixed-size text array.
- Important symbols: `procname_record`, `procname_get_value`, field type `array_text(sizeof(current->comm))`.
- Dependencies/integration: no locking; direct read from task struct.
- Risks/study notes: explicitly accepts racy reads against procname writes to avoid mutex/IRQ issues; consumers should treat it as best-effort.

## `sources/lttng-modules/src/lttng-context-sgid.c`
- Purpose: exports saved set-group-ID in the initial user namespace.
- Important symbols: `sgid_record`, `sgid_get_value`, `current_sgid()`.
- Dependencies/integration: same static-context template as gid/egid.
- Risks/study notes: host namespace mapping only; namespaced variant is `vsgid`.

## `sources/lttng-modules/src/lttng-context-suid.c`
- Purpose: exports saved set-user-ID in the initial user namespace.
- Important symbols: `suid_record`, `suid_get_value`, `current_suid()`.
- Dependencies/integration: same pattern as `uid/euid`.
- Risks/study notes: direct credential snapshot; namespaced variant is `vsuid`.

## `sources/lttng-modules/src/lttng-context-tid.c`
- Purpose: records host thread ID (`task_pid_nr(current)`).
- Important symbols: `tid_record`, `tid_get_value`.
- Dependencies/integration: standard `pid_t` context append.
- Risks/study notes: distinct from `pid`/`vpid`/`vtid`; useful to map exact thread rather than process group.

## `sources/lttng-modules/src/lttng-context-time-ns.c`
- Purpose: records time namespace inode number.
- Important symbols: `time_ns_record`, `time_ns_get_value`, `current->nsproxy->time_ns->ns.inum`.
- Dependencies/integration: compiled only for `CONFIG_TIME_NS`.
- Risks/study notes: follows the common namespace-context structure introduced later than the older namespace files.

## `sources/lttng-modules/src/lttng-context-uid.c`
- Purpose: exports real user ID in the initial user namespace.
- Important symbols: `uid_record`, `uid_get_value`, `current_uid()`.
- Dependencies/integration: uses `from_kuid_munged(&init_user_ns, ...)`.
- Risks/study notes: host-namespace identity, not caller namespace identity.

## `sources/lttng-modules/src/lttng-context-user-ns.c`
- Purpose: records current user namespace inode number.
- Important symbols: `user_ns_record`, `user_ns_get_value`, `current_user_ns()->ns.inum`.
- Dependencies/integration: compiled only under `CONFIG_USER_NS`.
- Risks/study notes: unlike many namespace contexts, it does not read through `nsproxy`.

## `sources/lttng-modules/src/lttng-context-uts-ns.c`
- Purpose: records UTS namespace inode number.
- Important symbols: `uts_ns_record`, `uts_ns_get_value`, `current->nsproxy->uts_ns->ns.inum`.
- Dependencies/integration: built only under `CONFIG_UTS_NS`.
- Risks/study notes: same zero-on-missing-`nsproxy` behavior as sibling namespace contexts.

## `sources/lttng-modules/src/lttng-context-vegid.c`
- Purpose: exports effective group ID translated in the current user namespace.
- Important symbols: `vegid_record`, `vegid_get_value`, `from_kgid_munged(current_user_ns(), current_egid())`.
- Dependencies/integration: namespaced counterpart to `egid`.
- Risks/study notes: output changes with namespace context, so it is not globally stable across containers.

## `sources/lttng-modules/src/lttng-context-veuid.c`
- Purpose: exports effective user ID translated in the current user namespace.
- Important symbols: `veuid_record`, `veuid_get_value`.
- Dependencies/integration: uses `current_user_ns()` instead of `init_user_ns`.
- Risks/study notes: namespaced counterpart to `euid`.

## `sources/lttng-modules/src/lttng-context-vgid.c`
- Purpose: exports real group ID translated in the current user namespace.
- Important symbols: `vgid_record`, `vgid_get_value`.
- Dependencies/integration: namespaced counterpart to `gid`.
- Risks/study notes: same generic context registration pattern.

## `sources/lttng-modules/src/lttng-context-vpid.c`
- Purpose: records virtual process ID (`task_tgid_vnr(current)`).
- Important symbols: `vpid_record`, `vpid_get_value`.
- Dependencies/integration: depends on current task namespace state; writes `0` if `current->nsproxy` is missing.
- Risks/study notes: comment highlights exit-path edge case where namespace lookup is unavailable.

## `sources/lttng-modules/src/lttng-context-vppid.c`
- Purpose: records parent process virtual PID.
- Important symbols: `vppid_record`, `vppid_get_value`, `rcu_dereference(current->real_parent)`, `task_tgid_vnr(parent)`.
- Dependencies/integration: combines RCU parent lookup with current-task namespace-based virtual translation.
- Risks/study notes: same future RCU-tracing recursion caveat as `ppid`; returns `0` if current `nsproxy` is absent.

## `sources/lttng-modules/src/lttng-context-vsgid.c`
- Purpose: exports saved set-group-ID translated in the current user namespace.
- Important symbols: `vsgid_record`, `vsgid_get_value`.
- Dependencies/integration: namespaced companion of `sgid`.
- Risks/study notes: semantically identical structure to other `v*gid` files.

## `sources/lttng-modules/src/lttng-context-vsuid.c`
- Purpose: exports saved set-user-ID translated in the current user namespace.
- Important symbols: `vsuid_record`, `vsuid_get_value`.
- Dependencies/integration: namespaced companion of `suid`.
- Risks/study notes: purely credential translation logic; no special locking.

## `sources/lttng-modules/src/lttng-context-vtid.c`
- Purpose: records virtual thread ID (`task_pid_vnr(current)`).
- Important symbols: `vtid_record`, `vtid_get_value`.
- Dependencies/integration: writes `0` if `current->nsproxy` is unavailable during exit scheduling.
- Risks/study notes: thread-scoped virtual ID; compare carefully with `vpid`.

## `sources/lttng-modules/src/lttng-context-vuid.c`
- Purpose: exports real user ID translated in the current user namespace.
- Important symbols: `vuid_record`, `vuid_get_value`.
- Dependencies/integration: namespaced counterpart to `uid`.
- Risks/study notes: straightforward credential translation; useful when traces are interpreted within container namespaces.

## `sources/lttng-modules/src/lttng-context.c`
- Purpose: owns generic context container management plus initialization of the global static `$ctx` set used by filters.
- Important symbols: global `lttng_static_ctx`, lookup helpers `lttng_kernel_find_context()` / `lttng_kernel_get_context_index()`, dynamic growth in `lttng_kernel_context_add_field()`, alignment computation `get_type_max_align()` / `lttng_context_update()`, lifecycle `lttng_context_init()` / `lttng_context_exit()`.
- Dependencies/integration: context appends call `init_type_enum_desc_sorted_entries()` on field types; `lttng_context_init()` eagerly registers a fixed set of built-in contexts, tolerating many optional failures with warnings.
- Risks/study notes: `largest_align` is computed from type metadata in bits then converted to bytes; static-context ordering matters because bytecode context relocation stores 16-bit field indexes.

## `sources/lttng-modules/src/lttng-counter-client-percpu-32-modular.c`
- Purpose: registers a modular counter transport implementing per-CPU, 32-bit, modular-arithmetic counters for event notifier/counter infrastructure.
- Important symbols: `client_config`, `counter_create/destroy/add/read/aggregate/clear`, `counter_hit()`, `lttng_counter_transport` named `"counter-per-cpu-32-modular"`.
- Dependencies/integration: wraps generic lib-counter API and LTTng channel-counter allocation; rejects dimension flags requesting explicit underflow/overflow tracking.
- Risks/study notes: only `LTTNG_EVENT_COUNTER_ACTION_INCREMENT` is implemented in `counter_hit()`; module init must call `wrapper_vmalloc_sync_mappings()` before transport registration.

## `sources/lttng-modules/src/lttng-counter-client-percpu-64-modular.c`
- Purpose: same transport pattern as the 32-bit file, but with per-CPU 64-bit modular counters.
- Important symbols: identical API surface, with `client_config.counter_size = COUNTER_SIZE_64_BIT` and transport name `"counter-per-cpu-64-modular"`.
- Dependencies/integration: same lib-counter and channel-counter glue.
- Risks/study notes: module description string still says `"32-bit overflow client"`, which looks like a copy/paste metadata bug rather than functional logic.

## `sources/lttng-modules/src/lttng-event-notifier-notification.c`
- Purpose: builds and sends event-notifier notifications, including optional capture payloads encoded as MessagePack and written to an event-notifier ring buffer.
- Important symbols: `struct lttng_event_notifier_notification`, `CAPTURE_BUFFER_SIZE`, capture helpers for enums/sequences/scalars, `notification_init()`, `notification_send()`, `record_error()`, exported `lttng_event_notifier_notification_send()`.
- Dependencies/integration: depends on bytecode interpreter outputs, msgpack writer APIs, probe user-memory copy helpers, event-notifier group ring-buffer ops, and optional error counters.
- Risks/study notes: capture buffer is fixed at 512 bytes to stay below kernel stack limits; failed/interpreter-invalid captures degrade to MsgPack `nil`; `validate_buffer_len()` reserves room for remaining empty captures, so partial encoding can be rolled back safely with saved writer positions.
