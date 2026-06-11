# Research: sources/bpf-next/kernel/events/core.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/kernel/events/core.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/kernel/events/core.c/chunk-a6fd6ab9f9ab-00001-of-00002_research.md` |
| 2 | 262144-384177 | `Docs/researches/chunks/sources/bpf-next/kernel/events/core.c/chunk-a6fd6ab9f9ab-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a6fd6ab9f9ab-00001-of-00002`

## `sources/bpf-next/kernel/events/core.c`

**Purpose:**  
This chunk is the core Linux `perf_event` implementation: event/context lifetime, PMU scheduling, sampling output, perf fd operations, mmap ring buffers, cgroup/task tracking, BPF/ksymbol side-band records, and guest-mediated PMU handling. It is central ABI-facing kernel code for `perf_event_open()`-created events and in-kernel perf users.

**Important symbols/configuration:**
- `struct perf_cpu_context`, `struct perf_event_context`, `struct perf_event_pmu_context`, `struct perf_cpu_pmu_context`: main scheduling/lifetime containers.
- `enum event_type_t`: scheduling flags for pinned/flexible, CPU/task, cgroup, guest, time/frozen state.
- `perf_ctx_lock()`, `perf_ctx_unlock()`, `event_function_call()`, `event_function_local()`: cross-CPU/context-safe mutation helpers.
- Sysctls: `perf_event_paranoid`, `perf_event_mlock_kb`, `perf_event_max_sample_rate`, `perf_cpu_time_max_percent`.
- Scheduling paths: `ctx_sched_in()`, `ctx_sched_out()`, `ctx_resched()`, `event_sched_in()`, `event_sched_out()`, `group_sched_in/out()`.
- Event lifecycle: `perf_install_in_context()`, `perf_remove_from_context()`, `perf_event_enable/disable()`, `perf_event_release_kernel()`, `_free_event()`.
- File ABI: `perf_fops` implements `.read`, `.poll`, `.unlocked_ioctl`, `.compat_ioctl`, `.mmap`, `.fasync`, `.release`.
- mmap/ring buffer paths: `perf_mmap()`, `perf_mmap_rb()`, `perf_mmap_aux()`, `ring_buffer_attach()`, `perf_mmap_close()`.
- Sampling/output: `perf_prepare_sample()`, `perf_prepare_header()`, `perf_output_sample()`, `perf_event_output*()`.
- Side-band records: task fork/exit, comm, namespaces, mmap, cgroup, AUX, lost samples, context switch, throttle, ksymbol, BPF.
- Conditional features: `CONFIG_CGROUP_PERF`, `CONFIG_PERF_GUEST_MEDIATED_PMU`, `CONFIG_GUEST_PERF_EVENTS`, `CONFIG_COMPAT`, `CONFIG_NO_HZ_FULL`, `CONFIG_HAVE_GUP_FAST`.

**Dependencies:**  
Heavy integration with kernel subsystems: scheduler/task state, SMP IPIs, RCU, raw spinlocks/mutexes, cgroups, BPF, trace events, hw breakpoints, memory management, file descriptors, proc sysctl, ring buffers, KVM guest callbacks, and architecture perf hooks. PMU behavior is delegated through `struct pmu` callbacks such as `add`, `del`, `start`, `stop`, `read`, `event_idx`, `commit_txn`, `sched_task`, `snapshot_aux`, and filter/address-sync hooks.

**Integration role:**  
This file coordinates the generic perf core with architecture/vendor PMU drivers and user-visible perf ABI. It decides when events are active, how groups are scheduled, how event counts and timestamps are exposed, how records are serialized into ring buffers, and how scheduler, mmap, exec, fork, cgroup, BPF, and guest transitions emit perf records.

**Risks and invariants:**
- Extremely concurrency-sensitive: many paths rely on exact lock ordering, RCU grace periods, IRQ-disabled sections, memory barriers, and refcount correctness.
- ABI-sensitive: sysctl names, perf record layouts, sample ordering, mmap page fields, read formats, and ioctl behavior are user-space contracts.
- Event context migration is subtle; `perf_event_ctx_lock()` exists because `event->ctx` can change while acquiring locks.
- Group scheduling must remain atomic from PMU perspective; partial group schedule-in is explicitly rolled back.
- mmap accounting and AUX buffer teardown are security/resource-sensitive; mistakes can leak pinned memory, stale buffers, or data.
- Sample size uses 16-bit `header->size`; AUX, stack, register, callchain, and read sample combinations must avoid overflow.
- Cgroup and guest-mediated PMU time accounting uses paired total/guest time contexts and release/acquire-style barriers.
- Side-band event delivery depends on global counters such as `nr_mmap_events`, `nr_comm_events`, `nr_bpf_events`; accounting bugs can silently drop records or keep scheduler hooks enabled.

**Study notes:**
- Start with context/event state transitions: `PERF_EVENT_STATE_*`, `ctx->is_active`, `event->state`, `event->oncpu`.
- Then trace lifecycle: allocation/install, enable, schedule-in/out, read/output, disable/remove/free.
- For ABI work, study `perf_output_sample()`, `perf_read_*()`, `perf_event_update_userpage()`, and `perf_fops`.
- For scheduler behavior, focus on `ctx_resched()`, `perf_event_context_sched_in/out()`, and hrtimer rotation.
- For BPF-relevant behavior in this chunk, inspect `PERF_EVENT_IOC_SET_BPF`, `perf_event_bpf_event()`, and BPF ksymbol emission.
- The chunk ends mid-definition at `struct perf_text_poke_event`; text-poke tracking implementation is incomplete in this view.

### Chunk 2: `chunk-a6fd6ab9f9ab-00002-of-00002`

## `sources/bpf-next/kernel/events/core.c` Chunk 2/2

**Purpose:** This chunk implements much of the Linux perf event core around record emission, overflow handling, software events, tracepoint/probe PMUs, BPF attachment, address filters, PMU registration/unregistration, `perf_event_open`, kernel counter creation, inheritance, CPU hotplug, sysfs exposure, and cgroup integration.

**Important symbols/configuration:**
- Record emitters: `perf_event_text_poke`, `perf_log_itrace_start`, `perf_report_aux_output_id`.
- Overflow path: `__perf_event_overflow`, `perf_event_overflow`, `perf_event_account_interrupt`, `bpf_overflow_handler`.
- Software event PMU: `perf_swevent`, `perf_swevent_event`, `do_perf_sw_event`, `perf_swevent_init`.
- Trace/probe PMUs under config gates:
  - `CONFIG_EVENT_TRACING`: tracepoint integration and BPF trace attachment.
  - `CONFIG_KPROBE_EVENTS`: dynamic kprobe PMU.
  - `CONFIG_UPROBE_EVENTS`: dynamic uprobe PMU.
  - `CONFIG_BPF_SYSCALL`: perf-event BPF overflow handlers.
  - `CONFIG_HAVE_HW_BREAKPOINT`: breakpoint sampling.
  - `CONFIG_CGROUP_PERF`: perf cgroup controller.
- User ABI entrypoint: `SYSCALL_DEFINE5(perf_event_open, ...)`.
- Kernel API exports: `perf_report_aux_output_id`, `perf_swevent_get_recursion_context`, `perf_trace_run_bpf_submit`, `perf_tp_event`, `perf_pmu_register`, `perf_pmu_unregister`, `perf_event_create_kernel_counter`, `perf_pmu_migrate_context`, `perf_allow_kernel`, `perf_event_sysfs_show`.

**Dependencies and integration role:**
- Depends heavily on kernel perf internals: `struct perf_event`, `struct pmu`, `perf_event_context`, ring buffers, sample formatting, PMU contexts, task contexts, SRCU/RCU, hrtimers, IRQ work, task work, cgroups, sysfs, and security hooks.
- Integrates perf with BPF by allowing perf-event programs on overflow and trace/kprobe/uprobe programs on tracing events, with type, sleepability, context-write, and tracepoint-offset validation.
- Integrates with tracing through `perf_trace_init`, `perf_trace_add/del`, `ftrace_profile_set_filter`, raw trace records, and tracepoint BPF submission.
- Integrates PMUs into sysfs via the `event_source` bus, exposing `type`, `perf_event_mux_interval_ms`, optional `nr_addr_filters`, and optional topology `cpumask`.
- Integrates CPU hotplug by maintaining online masks per PMU scope and migrating scoped PMU contexts when a CPU goes offline.

**Key behavior:**
- Overflow handling accounts interrupt frequency, throttles excessive samples, optionally pauses/resumes AUX output, invokes BPF handlers, manages event limits, queues `SIGTRAP` task work, calls the event overflow output handler, and wakes async users.
- Software events use per-CPU hash tables keyed by type/config and RCU hlist traversal. Period accounting uses `period_left` and can emit multiple overflow samples for accumulated counts.
- `perf_copy_attr` is the central userspace ABI sanitizer for `perf_event_attr`: size compatibility, reserved fields, sample/read masks, branch sampling, register masks, user stack size, cgroup sample availability, weight exclusivity, inherit rules, and `sigtrap` constraints.
- `perf_event_alloc` initializes event lifetime state, handlers, PMU binding, cgroup binding, address filter storage, callchain resources, security accounting, and PMU event-list membership.
- `perf_event_open` validates flags, permissions, target task/cpu/cgroup, grouping, PMU context selection, output redirection, AUX pairing, exclusive installability, and finally installs the event and fd.
- PMU registration fills default callbacks, allocates per-CPU PMU contexts, creates sysfs devices when the PMU bus is active, and publishes the PMU through `pmu_idr` and `pmus`.

**Risks and sharp edges:**
- Concurrency is central: many paths rely on exact locking order across `ctx->mutex`, `ctx->lock`, `pmus_lock`, RCU/SRCU, `mmap_mutex`, task `exec_update_lock`, and PMU `events_lock`.
- BPF attachment validation is security-sensitive; wrong event/program type matching or context offset validation could expose invalid trace context access.
- `sigtrap` handling is subtle because overflows can happen in NMI/IRQ contexts and must not signal arbitrary tasks or lose pending trap state.
- Address filter parsing accepts userspace strings and path lookups; validation distinguishes kernel ranges from file-backed per-task filters and must avoid stale path/filter state.
- PMU unregister must synchronize against event creation and existing events; incorrect ordering can cause use-after-free or leave partially created events.
- Inheritance and task exit paths use parent/child event references, cloned contexts, and task lifetime rules; mistakes here can leak counts, lose wakeups, or UAF task references.
- CPU hotplug migration depends on PMU scope masks and context migration order; bugs can strand events on offline CPUs.

**Study notes:**
- Read this chunk around three main flows: event creation (`perf_event_open` → `perf_event_alloc` → `perf_init_event`), event delivery (`perf_swevent_event`/PMI → `__perf_event_overflow`), and PMU lifecycle (`perf_pmu_register`/`perf_pmu_unregister`).
- Treat config guards as separate feature layers: base perf works without tracing/BPF/cgroups, while each guard adds PMU types or attachment behavior.
- For ABI work, focus on `perf_copy_attr`, `perf_event_set_output`, `perf_event_set_clock`, and `perf_event_set_filter`; these are direct userspace-facing validation surfaces.
- For binary/tooling relevance, note emitted record types: `PERF_RECORD_TEXT_POKE`, `PERF_RECORD_ITRACE_START`, `PERF_RECORD_AUX_OUTPUT_HW_ID`, raw tracepoint samples, software samples, and AUX-related event relationships.
