# Chunk Research: chunk_89851d0938b3_0001

Source path: `sources/linux/kernel/events/core.c`
Line range: 1-10415

## Scope

This chunk covers the beginning and most of the core implementation of Linux perf events. It includes remote execution helpers, context locking and time accounting, PMU/event group scheduling, event installation/removal/enabling/disabling, read/ioctl/mmap file operations, ring-buffer attachment, guest and mediated vPMU hooks, sample preparation/output, and many side-band record emitters through the beginning of text-poke event support. The file continues after this chunk, so later event record implementation, event creation/syscall validation, PMU registration, CPU hotplug, inheritance, and initialization details are cross-chunk dependencies.

## APIs And Entry Points

- Remote execution helpers: `task_function_call()`, `cpu_function_call()`, `event_function_call()`, and `event_function_local()` route operations to the CPU that owns a task or event context. These are the backbone for mutating active events without racing scheduler movement.
- Context and PMU control: `perf_cpu_task_ctx()`, `perf_pmu_disable()`, `perf_pmu_enable()`, `perf_pmu_resched()`, and the internal `ctx_sched_in()` / `ctx_sched_out()` family program or unprogram events on PMUs.
- Event lifecycle exports: `perf_event_enable()`, `perf_event_disable()`, `perf_event_disable_local()`, `perf_event_disable_inatomic()`, `perf_event_refresh()`, `perf_event_period()`, `perf_event_pause()`, `perf_event_release_kernel()`, and `perf_event_read_value()` expose kernel-facing control over perf events.
- Scheduler hooks: `__perf_event_task_sched_out()`, `__perf_event_task_sched_in()`, `perf_event_task_tick()`, `perf_sched_cb_inc()`, and `perf_sched_cb_dec()` connect perf to context switches, ticks, frequency adjustment, throttling, and PMU-specific scheduling callbacks.
- Exec/fork/mm hooks: `perf_event_exec()`, `perf_event_fork()`, `perf_event_comm()`, `perf_event_namespaces()`, and `perf_event_mmap()` emit side-band records and maintain address filters.
- Ring buffer and file operations: `perf_fops` implements `.release`, `.read`, `.poll`, `.unlocked_ioctl`, compat ioctl, `.mmap`, and `.fasync`; `ring_buffer_get()`, `ring_buffer_put()`, `perf_event_wakeup()`, and `perf_mmap()` manage userspace output buffers.
- Sample APIs: `perf_prepare_sample()`, `perf_prepare_header()`, `perf_output_sample()`, `perf_event_output()`, `perf_event_output_forward()`, and `perf_event_output_backward()` build and emit `PERF_RECORD_SAMPLE` payloads.
- Guest/KVM-facing APIs: under mediated guest PMU support, `perf_create_mediated_pmu()`, `perf_release_mediated_pmu()`, `perf_load_guest_context()`, and `perf_put_guest_context()` coordinate host/guest PMU ownership. Under guest perf support, `perf_register_guest_info_callbacks()` and `perf_unregister_guest_info_callbacks()` install static-call-backed guest helpers.
- Side-band emitters in this chunk include read, task fork/exit, comm, namespaces, cgroup, mmap, AUX, lost samples, context switch, throttle/unthrottle, ksymbol, BPF, and deferred callchain records. The text-poke emitter begins at the end of the chunk but is incomplete here.

## Control Flow

Event mutation is carefully redirected to the owning execution context. Public paths lock `perf_event_context::mutex`, then use `event_function_call()` to either send an IPI to the event CPU/task or fall back to a locked inactive context. The callback runs with interrupts disabled and `perf_ctx_lock()` held over the CPU context and optional task context. This pattern is used for removal, enable/disable, period changes, and other operations that must serialize with scheduling.

Event installation starts by assigning the event's context with a release store in `perf_install_in_context()`. Disabled events can be attached directly when the context already has events, but active or first events use `__perf_install_in_context()` on the target CPU/task. That path locks CPU/task contexts, adds the event with `add_event_to_ctx()`, and calls `ctx_resched()` when hardware needs to be reprogrammed.

Scheduling is priority ordered: CPU pinned, task pinned, CPU flexible, task flexible. `ctx_resched()` schedules out affected groups, then calls `perf_event_sched_in()` to schedule pinned groups before flexible groups across CPU and task contexts. `visit_groups_merge()` merges per-CPU, any-CPU, and cgroup-filtered group trees in `group_index` order, so scheduling sees a single ordered stream per PMU.

Group scheduling is transactional at the PMU level. `group_sched_in()` starts a PMU transaction, schedules the leader and siblings, and rolls back partial groups on failure. `group_can_go_on()` enforces software-only, exclusive, and hardware availability constraints. Failed pinned groups become `PERF_EVENT_STATE_ERROR` and trigger wakeups; failed flexible groups mark `rotate_necessary` and start the PMU mux hrtimer.

Context switching takes a fast path for equivalent cloned task contexts. `perf_event_context_sched_out()` can swap `task->perf_event_ctxp` pointers between parent/child-equivalent contexts when generations match, no pinning is present, and no no-switch-fast constraints exist. Otherwise it disables PMUs, invokes scheduler callbacks, and schedules out all task events. `perf_event_context_sched_in()` schedules the incoming task context and may temporarily schedule out CPU flexible events when task pinned events need priority.

Reads have several paths. `perf_event_read_local()` is NMI-safe for local non-inherited events and avoids cross-CPU calls. Normal reads use `perf_event_read()` to IPI active events or update inactive event time under the context lock. File `.read` chooses `perf_read_group()` or `perf_read_one()` based on `PERF_FORMAT_GROUP`, and exported `perf_event_read_value()` also aggregates children under `child_mutex`.

Mmap setup uses `perf_mmap()` under `event->mmap_mutex`, validates shared mapping size and inherited task restrictions, and maps either the main ring buffer (`perf_mmap_rb()`) or AUX area (`perf_mmap_aux()`). It charges locked memory against perf/user limits and RLIMIT_MEMLOCK, sets `VM_DONTCOPY|VM_DONTEXPAND|VM_DONTDUMP`, attaches vmops, maps ring pages, and unwinds accounting and ring-buffer attachment on failure.

Sample emission starts from `__perf_event_output()`: it holds RCU, prepares sample data, prepares a header, reserves output space with the chosen begin function, writes ordered sample fields in `perf_output_sample()`, and ends output. Sample preparation populates dependent fields such as IP, callchain, raw placeholder, branch stack, user/intr regs, user stack, physical address, cgroup ID, page sizes, and inline AUX samples.

Side-band events use the shared `perf_iterate_sb()` traversal. CPU-wide side-band events are held in per-CPU `pmu_sb_events`; task events are found through the current task context. Each record family builds a compact stack-local event structure, calls `perf_event_header__init_id()` when `sample_id_all` applies, reserves ring-buffer space, writes the fixed and variable payload, emits sample ID trailer fields, and restores header size/type after per-event expansion.

## State And Data Structures

- `perf_cpu_context` is per-CPU and owns the CPU context, current task context pointer, cgroup pointer, scheduling heap storage, and per-PMU CPU contexts reached through each PMU.
- `perf_event_context` owns event groups, event list, PMU-context list, locks, active flags, generation, pin count, task pointer, time accounting, cgroup counters, and no-switch-fast counters.
- `perf_event_pmu_context` binds a context to one PMU, tracks active pinned/flexible lists, refcount, cgroup and frequency counts, and mux rotation state.
- Event states use `PERF_EVENT_STATE_*` values with effective state adjusted by group leaders. Time accounting is state-driven: enabled/running time increments only when state is inactive/active, and group leader OFF state suppresses sibling effective state.
- `ctx->is_active` uses `EVENT_*` flags (`EVENT_FLEXIBLE`, `EVENT_PINNED`, `EVENT_TIME`, `EVENT_FROZEN`, `EVENT_CPU`, `EVENT_CGROUP`, `EVENT_GUEST`) to track active scheduling classes and time validity. `EVENT_FROZEN` preserves time during multi-step mutations until `perf_ctx_unlock()`.
- Pinned and flexible groups are red-black trees ordered by CPU, PMU, optional cgroup, and insertion `group_index`. Rotation deletes and reinserts flexible groups to move them to the tail.
- Static counters such as `nr_mmap_events`, `nr_comm_events`, `nr_task_events`, `nr_switch_events`, `nr_ksymbol_events`, `nr_bpf_events`, `nr_cgroup_events`, `nr_text_poke_events`, and `nr_build_id_events` gate expensive scheduler/mm/side-band hooks.
- Sysctls in this chunk configure paranoid mode, mlock budget, sample rate, and CPU time budget. `perf_sample_event_took()` dynamically lowers the sample rate when interrupt handling exceeds the allowed moving average.
- Ring-buffer state is attached through `event->rb`, `rb->event_list`, mmap and AUX mmap refcounts, `rb->poll`, wakeup counters, `aux_in_sampling`, and `aux_in_pause_resume`.
- Address filters live behind `perf_event_addr_filters(event)` with filter ranges and generation counters. VM mapping changes adjust ranges and restart active events so PMU callbacks can sync filters on next schedule-in.
- Mediated guest PMU state uses per-CPU `guest_ctx_loaded` plus global atomics for include-guest events and mediated PMU VM counts.

## Dependencies

This chunk depends on perf public/internal definitions from `linux/perf_event.h` and `kernel/events/internal.h`, including `struct perf_event`, `struct pmu`, `struct perf_buffer`, event states, sample formats, output helpers, and PMU callback contracts.

Scheduler and CPU dependencies include `task_curr()`, task context pointers, `smp_call_function_single()`, irq/preempt primitives, hrtimers, tick dependencies, CPU topology masks, and per-CPU storage. Correctness relies on scheduler hooks invoking `__perf_event_task_sched_out()` and `__perf_event_task_sched_in()` with interrupts disabled.

Memory-management dependencies include VMA flags, `mmap` vmops, page-table walking, GUP-fast, RLIMIT and pinned/locked VM accounting, `d_path()`, inode/device metadata, hugetlb checks, and `build_id_parse_nofault()`.

Cgroup dependencies are conditional on `CONFIG_CGROUP_PERF`, including `perf_cgroup_from_task()`, css lifetime management, cgroup IDs, recursive ancestor matching, and per-cgroup per-CPU time storage.

BPF, ksymbol, namespace, KVM/guest, hardware breakpoint, user unwind, security, and fasync/poll subsystems are integrated through conditional code and external helpers. PMU drivers must provide callbacks such as `add`, `del`, `start`, `stop`, `read`, `start_txn`, `commit_txn`, `cancel_txn`, `event_idx`, `snapshot_aux`, `addr_filters_sync`, `sched_task`, and optional mapping/filter hooks.

## Risks And Invariants

- Lock ordering is central: task `perf_event_mutex`, context `mutex`, child mutex, context raw spinlock, mmap mutex, AUX mutex, and PMU/hotplug locks have documented nesting. Violating this can deadlock with scheduler, exit, fork, or event migration paths.
- Event context migration requires `perf_event_ctx_lock()` retry logic because `event->ctx` can change while waiting for a mutex. Accessors that skip this are only valid under stricter kernel-user assumptions.
- `ctx->is_active` and time offsets use release/acquire-style barriers. Missing barriers can make readers observe active state with stale timestamps or `oncpu` values.
- Scheduler fast context swapping is only valid for equivalent cloned contexts with stable generation and no pinning or no-switch-fast events. Inherited events with `PERF_SAMPLE_READ` deliberately block the fast path.
- Group scheduling must be all-or-nothing. Partial group failure is rolled back manually; new PMU callbacks or group capability changes must preserve transaction semantics.
- Ring-buffer reassignment races with AUX output and mmap close. `ring_buffer_attach()` stops AUX events before swapping `event->rb`, uses RCU list deletion/attachment, and may synthesize wakeups that would otherwise be missed.
- Sample output often runs in IRQ/NMI-sensitive contexts. Code avoids sleeping locks, uses precomputed or lockless time snapshots, and includes overflow checks around 16-bit record sizes.
- Dynamic interrupt throttling can reduce global sample rate. Disabling CPU-time throttling through sysctl is explicitly warned as potentially hanging the system.
- Side-band record strings are manually aligned and zero padded before output. Failure to preserve padding can leak stack or heap data to userspace.
- Cgroup time accounting recursively updates ancestor cgroups and uses active flags with store-release semantics. Guest transitions must not incorrectly stop total time for vPMU cases.
- Mediated PMU accounting prevents include-guest perf events from coexisting with mediated PMU VMs. Races are serialized by `perf_mediated_pmu_mutex` and atomics.

## Unresolved Cross-Chunk References

- The requested range ends at the declaration of `struct perf_text_poke_event`; the matching output function, public text-poke emitter, and subsequent record families continue after line 10415.
- Event allocation, `perf_event_open` syscall validation, PMU lookup/registration, attribute copying, security checks, BPF/filter attachment, address-filter parsing, and event accounting increments are referenced but not fully visible in this chunk.
- Inheritance and task-exit cleanup are only partially visible through release/removal helpers and scheduler fast-path comments. The full fork/exit event cloning and cleanup machinery likely appears later in this file.
- PMU registration and CPU hotplug behavior are represented by globals and callbacks but not completed here; later chunks must explain how `pmus`, `pmus_srcu`, online masks, and per-CPU PMU contexts are initialized and migrated.
- Output helper implementations such as `perf_output_begin()`, `perf_output_end()`, `__output_copy()`, ring-buffer allocation/free, and AUX buffer internals are external to this chunk or defined elsewhere.
- Several weak or arch hooks (`arch_perf_update_userpage()`, `perf_arch_misc_flags()`, `perf_arch_instruction_pointer()`, page-size helpers, guest callbacks) need architecture-specific chunks to fully describe behavior.
