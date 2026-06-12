# Chunk Research: chunk_91b879cbac11_0002

Source: `sources/linux/kernel/events/core.c`
Line range: 10416-15411

## Scope Summary

This chunk contains the latter half of Linux perf core event handling. It covers sideband record emission for text pokes, instruction trace, and AUX output IDs; generic overflow and BPF overflow handling; software, tracepoint, kprobe, uprobe, breakpoint, CPU-clock, and task-clock PMU implementations; address and trace filters; PMU sysfs registration/unregistration; perf event allocation and `perf_event_open`; kernel counter creation; PMU context migration; task exit and fork inheritance; CPU hotplug/reboot perf teardown; global perf initialization; sysfs init; and the visible start of `CONFIG_CGROUP_PERF` integration.

## APIs And Entry Points

- `perf_event_text_poke()` emits `PERF_RECORD_TEXT_POKE` sideband records to sideband consumers when `nr_text_poke_events` is nonzero. It uses `perf_iterate_sb()` and per-event filtering via `event->attr.text_poke`.
- `perf_event_itrace_started()`, `perf_log_itrace_start()`, and `perf_report_aux_output_id()` maintain and emit instruction-trace/AUX metadata records. `perf_report_aux_output_id()` is exported GPL.
- `perf_event_account_interrupt()` wraps `__perf_event_account_interrupt()` and participates in throttling and frequency-period adjustment.
- `perf_event_overflow()` is the hardware-PMI overflow entry point. It asserts interrupts are disabled and delegates to `__perf_event_overflow()`.
- Software event API includes `perf_swevent_get_recursion_context()`, `perf_swevent_put_recursion_context()`, `___perf_sw_event()`, and `__perf_sw_event()`. The recursion context getter is exported GPL.
- Tracepoint API includes `perf_trace_run_bpf_submit()` and `perf_tp_event()`, both exported GPL when event tracing is enabled.
- BPF attachment APIs include `perf_event_set_bpf_prog()` and `perf_event_free_bpf_prog()`. Non-tracing events attach BPF through overflow handlers; tracing events attach through trace/kprobe/uprobe machinery.
- Hardware breakpoint delivery is exposed through `perf_bp_event()` when `CONFIG_HAVE_HW_BREAKPOINT` is set.
- Filter APIs include `perf_event_set_filter()` for tracepoint filters or address filters, and internal parser/application helpers for address filters.
- PMU registration API includes exported `perf_pmu_register()` and `perf_pmu_unregister()`. `perf_event_sysfs_show()` is also exported GPL for PMU sysfs event attributes.
- User-facing event creation is `SYSCALL_DEFINE5(perf_event_open, ...)`. Kernel-facing creation is exported `perf_event_create_kernel_counter()`.
- Lifecycle APIs include `perf_event_exit_task()`, `perf_event_free_task()`, `perf_event_delayed_put()`, `perf_event_get()`, `perf_get_event()`, `perf_event_attrs()`, `perf_allow_kernel()`, `perf_event_init_task()`, `perf_event_init_cpu()`, `perf_event_exit_cpu()`, and `perf_event_init()`.
- `perf_pmu_migrate_context()` is exported GPL and migrates per-CPU PMU events from one CPU context to another.
- With `CONFIG_CGROUP_PERF`, the chunk defines `perf_event_cgrp_subsys` callbacks for perf cgroup allocation, free, online, and task attach.

## Control Flow

- Text-poke sideband flow checks a global counter, builds a packed record with aligned old/new byte payloads, initializes ID sample metadata, opens a perf output handle, copies fixed and variable payloads, appends optional padding and ID sample data, and closes the output.
- Overflow flow starts in `perf_event_overflow()` or software hrtimers and funnels into `__perf_event_overflow()`. It skips non-sampling counters, accounts interrupt throttling, optionally pauses AUX output, runs attached BPF overflow programs, enforces `event_limit`, schedules `sigtrap` task work when requested, invokes the configured overflow handler, queues async wakeups, and optionally resumes AUX output.
- Software event flow uses a per-CPU `swevent_htable` keyed by `(type, event_id)`. Producers disable preemption, acquire recursion context, initialize sample data, RCU-walk the matching hlist, filter by type/config/exclude flags, add counts, and trigger sampling overflow when period accounting crosses threshold.
- Software PMU scheduling flow allocates per-CPU hlist storage lazily with reference counts. `perf_swevent_init()` rejects branch sampling, forwards CPU/task clock software IDs to their dedicated PMUs by rewriting `attr.type`, increments static keys for real software IDs, and installs `sw_perf_event_destroy()` for root events.
- Tracepoint flow initializes events through `perf_trace_init()`, filters raw records through ftrace predicates, sends samples to all matching events in the tracepoint hlist, and optionally also targets a different task context by locking `task->perf_event_ctxp` and iterating its pinned and flexible tracepoint groups. BPF trace programs may short-circuit submission before perf delivery.
- Kprobe/uprobe PMU init validates PMU type, privilege, no branch stack, retprobe/ref-counter config, and delegates to `perf_kprobe_init()` or `perf_uprobe_init()`.
- Address-filter flow parses comma/space/newline separated action/source tokens into a temporary list, validates kernel vs file sources, resolves file paths with `kern_path()`, validates with PMU `addr_filters_validate()`, splices new filters under `addr_filters.lock`, frees old paths, and reapplies ranges to children by scanning VMAs under `mmap_read_lock()`.
- CPU-clock and task-clock PMUs update `event->count` by diffing `hw.prev_count` against `local_clock()` or context time. Sampling uses a pinned hard hrtimer whose callback reads the event, prepares data, checks exclude/idle rules, calls overflow handling, and forwards the timer by at least 10 microseconds.
- PMU registration flow takes `pmus_lock`, allocates a type ID, optionally creates a sysfs device, allocates one `perf_cpu_pmu_context *` per possible CPU, initializes transaction/default callbacks, event lists, and finally swaps the PMU into `pmu_idr` and `pmus` under RCU visibility. Unregistration removes ID/list visibility, synchronizes SRCU and RCU against creation/readers, optionally refuses removal when `event_unmapped` prevents forced detach, detaches all live events, and frees PMU resources.
- `perf_init_event()` resolves an event PMU by trying the parent PMU first, decoding extended hardware/cache types, direct `pmu_idr` lookup, and finally walking all PMUs. `perf_try_init_event()` pins the module, sets `event->pmu`, runs `pmu->event_init()`, validates extended register/exclude capability/scope cpumask constraints, and cleans up on failure.
- `perf_event_alloc()` constructs the `perf_event`, initializes lists/locks/refcounts/owner-independent fields, inherits clock/BPF/overflow handler from parent when needed, sets sample periods, rejects unsupported inherited sample-read combinations, initializes the PMU, attaches task data, validates uncore/cgroup/AUX options, connects cgroup state, initializes exclusivity, allocates/clones address-filter ranges, allocates callchain buffers, runs security and mediated-PMU accounting, accounts global event counters, and adds the event to the PMU event list.
- `perf_event_open` flow is: validate flags and copy attributes; run security/paranoid/lockdown checks; handle cgroup mode and fd allocation; enter `pmus_srcu`; resolve group fd and target task; allocate event; validate sampling interrupt capability and optional clock ID; lock target credentials with `exec_update_lock`; find and lock the perf context; validate online CPU, group hierarchy/clock/CPU/context/exclusive/pinned/PMU compatibility; obtain `pmu_ctx`; set output redirection; validate sample size and AUX pairing; ensure exclusive installability; create anon inode file; optionally move a pure software group to hardware context; precalculate header sizes; install event into context; add owner list entry; install fd. Error paths unwind `pmu_ctx`, context pinning, task lock/reference, event reference, and unused fd.
- `perf_event_create_kernel_counter()` mirrors event allocation and context install without grouping, output fd, user owner, or AUX output/action support. It marks `event->owner = TASK_TOMBSTONE`.
- PMU context migration removes matching per-CPU events and siblings from source pinned/flexible groups, drops their PMU context references, RCU-quiesces, then installs siblings before leaders on the destination context.
- Task exit flow removes user-owned events from the owner's list with release ordering, pins and tombstones the task context, schedules out events, emits task exit sideband records before freeing children, syncs inherited child counts into parent events, wakes pollers, and optionally waits during fork-failure cleanup until references drop enough to avoid UAF on the never-lived task.
- Fork inheritance flow walks parent pinned and flexible groups, suppresses non-inheritable or disallowed `sigtrap` events, lazily allocates the child context, clones events with parent references under `child_mutex`, copies frequency periods and handlers, links into child context and parent child list, preserves AUX child pairing, and marks cloned contexts when all inherited events succeeded.
- CPU hotplug/reboot flow maintains perf online masks per PMU scope, migrates scoped PMU contexts to another CPU in the same topology scope where possible, removes remaining CPU events on outgoing CPUs, lazily allocates software event hlist storage on incoming CPUs, and marks per-CPU contexts online/offline under context mutexes.
- Global init initializes IDR/SRCU/per-CPU contexts/masks, registers software and clock PMUs plus trace/probe PMUs, initializes the boot CPU, registers reboot notifier, initializes hardware breakpoint support, creates the perf event cache, and asserts mmap-page ABI layout. A later `device_initcall` registers the PMU bus and allocates sysfs devices for already-registered PMUs.

## State And Data Structures

- Per-event state touched here includes `event->attr`, `event->hw` period/interrupt/hrtimer fields, `event->count`, `event->state`, `event->pending_*`, `event->overflow_handler`, `event->prog`, `event->bpf_cookie`, `event->clock`, `event->pmu`, `event->pmu_ctx`, `event->ctx`, `event->child_list`, `event->owner`, `event->addr_filters`, and AUX relationships.
- Per-CPU state includes `swevent_htable`, `__perf_regs`, `nop_txn_flags`, `perf_cpu_context`, `pmu_sb_events`, `sched_cb_list`, and perf online topology masks.
- Global/event accounting state includes `pmu_idr`, `pmus`, `pmus_lock`, `pmus_srcu`, `pmu_bus_running`, `nr_*_events` counters, `perf_sched_count`, `perf_sched_events` static key, `perf_swevent_enabled[]` static keys, and PMU sysfs device state.
- PMU state includes type ID, name, scope, capabilities, sysfs device/attributes, per-CPU PMU contexts, transaction callbacks, event callbacks, `events` list protected by `events_lock`, and optional address-filter capabilities.
- Address-filter state includes parent-level filter lists, file path references, number of file filters, generation counter, and per-event `addr_filter_ranges`.
- Task/context state includes `task->perf_event_ctxp`, `task->perf_event_mutex`, `task->perf_event_list`, `task->perf_recursion`, context lists/groups, `ctx->mutex`, `ctx->lock`, `ctx->task`, clone parent metadata, and per-task perf cgroup data.

## Dependencies And Integration Points

- Depends heavily on earlier/later perf core helpers not defined in this chunk, including context pinning/locking/install/removal, group iteration macros, ring-buffer output, sample preparation, AUX helpers, event freeing/unaccounting, exclusive/mediated PMU helpers, sideband iteration, cgroup connection, and security hooks.
- Integrates with BPF (`bpf_prog`, `bpf_prog_run`, `perf_event_attach_bpf_prog`, trace-call BPF), ftrace/tracepoints (`perf_trace_init`, filters, raw records), kprobes/uprobes, hardware breakpoints, hrtimers, RCU/SRCU, task work, irq work, cpuhotplug/reboot notifiers, sysfs/device core, IDR, cgroups, lockdown/security modules, ptrace permissions, namespaces, pid/task references, VMA/path lookup, topology cpumasks, tick/nohz dependencies, and kernel module refcounts.
- PMU sysfs exposes `type`, `perf_event_mux_interval_ms`, optional `nr_addr_filters`, and optional topology `cpumask`; changing mux interval updates all online CPU PMU contexts by remote CPU function calls.
- `perf_event_open` integrates file descriptors and anon inode files with event lifetime; file operations and release logic are outside this chunk but are critical consumers of the installed `perf_event`.

## Risks And Edge Cases

- Locking order and lifetime are high risk. This chunk mixes `ctx->mutex`, `ctx->lock`, `pmus_lock`, PMU `events_lock`, `event->mmap_mutex`, `child_mutex`, RCU, SRCU, task `exec_update_lock`, and irq/preempt-disabled contexts. Several comments document races against exec, PMU unregister, perf mmap close, release, and task exit.
- `sigtrap` overflow handling schedules task work from NMI or resume context and relies on `pending_work` ID hashing to detect unexpected repeated kernel overflows. Wrong ordering can lose signals, warn spuriously, or leak references.
- BPF attachment has strict type/context constraints. Precise-IP perf event programs that call stack helpers require full callchain sampling; tracing/kprobe/uprobe programs must match trace event type and context offset limits. Misclassification risks verifier/security bypasses or crashes.
- Software event overflow accounting intentionally bounds repeated overflow processing with `MAX_INTERRUPTS` and throttling. Period arithmetic uses signed `period_left`; mistakes can under-sample, over-sample, or spin on software events.
- Address-filter parsing mutates token buffers, maintains path references, and increments `nr_file_filters` during parse. Failure paths must free temporary filters and reset file-filter count; successful replacement must avoid racing children and mmap updates.
- Output redirection rejects cross-CPU, cross-task, mixed-clock, mixed-direction, and incompatible AUX buffers. It must serialize with active mmap state to avoid ring-buffer lifetime bugs.
- `perf_pmu_unregister()` cannot force-detach PMUs using `event_unmapped` while events remain, and must synchronize both SRCU and RCU because PMU lookup paths use both. Incorrect sequencing could create events on a disappearing PMU or produce UAF through `event->pmu`.
- Group movement in `perf_event_open` removes an existing pure software group from one PMU context and reinstalls siblings before leaders in the target hardware context. The order is delicate because leaders can install siblings through group lists.
- Task exit/fork failure handles never-lived tasks and inherited children. The code explicitly waits for references during fork cleanup to avoid `_free_event()` dropping `event->hw.target` after the task has been freed.
- CPU hotplug migration depends on topology masks and PMU scope. If no target CPU exists for a scoped PMU, outgoing CPU events are removed rather than migrated.
- Permissions are layered: perf paranoid, `perfmon_capable()`, ptrace access, `CAP_KILL` for `sigtrap`, lockdown for interrupt register samples, `CAP_SYS_ADMIN` for uprobes, and kernel sampling checks. Missing one check changes observable kernel data exposure.

## Unresolved Cross-Chunk References

- Event free/unaccount paths are referenced through `__free_event`, `free_event()`, `put_event()`, `put_ctx()`, `put_pmu_ctx()`, and `_free_event()` comments, but their definitions and full ordering are outside this chunk.
- Core context operations such as `find_get_context()`, `perf_install_in_context()`, `perf_remove_from_context()`, `add_event_to_ctx()`, `ctx_sched_out()`, `task_ctx_sched_out()`, `perf_unpin_context()`, `perf_pin_task_context()`, `unclone_ctx()`, and event group iteration macros are used extensively but defined outside the range.
- Ring-buffer and mmap lifetime details for `perf_output_begin/end`, `ring_buffer_get/put/attach`, `perf_mmap_close()`, `perf_fops`, and `perf_event_validate_size()` are outside this chunk.
- AUX event implementation details for `perf_event_aux_pause()`, `perf_need_aux_event()`, `perf_get_aux_event()`, AUX output ring-buffer behavior, and AUX action validation are outside this range.
- Security, cgroup, mediated PMU, exclusive event, and perf context data helpers are called but not defined here: `security_perf_event_open/alloc`, `security_locked_down`, `perf_cgroup_connect`, `perf_cgroup_switch`, `attach_perf_ctx_data`, `detach_task_ctx_data`, `exclusive_event_*`, and `mediated_pmu_account_event()`.
- PMU-specific `event_init`, trace/kprobe/uprobe init/destroy, hardware breakpoint initialization, architecture register validation, and topology helpers are external integration points.
- The chunk ends at `DEFINE_STATIC_CALL_RET0(perf_snapshot_branch_stack, ...)`; any following static-call users or final file epilogue are outside this report.
