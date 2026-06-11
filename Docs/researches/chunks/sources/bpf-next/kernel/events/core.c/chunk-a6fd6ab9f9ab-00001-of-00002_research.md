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
