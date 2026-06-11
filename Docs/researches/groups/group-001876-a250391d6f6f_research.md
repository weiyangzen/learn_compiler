## `sources/bpf-next/drivers/hv/hyperv_vmbus.h`
Purpose: primary internal Hyper-V VMBus header for Linux guest-side bus/channel management. It defines monitor-page layout, per-CPU SynIC context, global `hv_context`/`vmbus_connection`, ring-buffer APIs, device/channel lifecycle entry points, utility-service hooks, and testing/sysfs helpers.

Important symbols/configuration: `HV_UTIL_TIMEOUT`/`HV_UTIL_NEGO_TIMEOUT`; `hv_monitor_page` layout mirrors hypervisor ABI; `hv_per_cpu_context` distinguishes host-visible SynIC pages from paravisor-only pages and adds `post_msg_page` for TDX/paravisor `HVCALL_POST_MESSAGE`; `vmbus_connection` centralizes interrupt pages, monitor pages, channel tables, workqueues, suspend bookkeeping, and offer-delivery completions; `vmbus_signal_eom()` conditionally writes `HV_MSR_EOM` vs `hv_para_set_synic_register()` for confidential guests.

Dependencies/integration: tightly coupled to `asm/mshyperv.h`, `linux/hyperv.h`, `hyperv/hvhdk.h`, channel/device types declared elsewhere, and `CONFIG_HYPERV_VMBUS` / `CONFIG_HYPERV_TESTING`. This header is the contract between VMBus core, Hyper-V util drivers, interrupt paths, and ring-buffer code.

Risks: many structures are ABI-shaped and page-layout-sensitive; incorrect sizing/alignment would break hypercalls or monitor-page parsing. Concurrency is explicit: `channel_mutex`, `spinlock_t`, atomics, per-CPU pages, and the `vmbus_signal_eom()` compare-exchange are all correctness-critical. Confidential-VM branches mean call paths differ materially by isolation mode.

Study notes: track how `relid` mapping, interrupt pages, and offer workqueues interact in implementation files; `hv_is_allocated_cpu()`/`hv_clear_allocated_cpu()` imply CPU assignment state is derived from perf channels rather than standalone ownership metadata.

## `sources/bpf-next/drivers/hv/mshv.h`
Purpose: small shared header for Microsoft Hyper-V root/VMM helpers.

Important symbols/configuration: `mshv_field_nonzero()` is a validation macro for checking reserved fields are zeroed using `memchr_inv`; exported helper prototypes are `hv_call_get_vp_registers()`, `hv_call_set_vp_registers()`, and `hv_call_get_partition_property()`.

Dependencies/integration: depends on `hyperv/hvhdk.h` types such as `union hv_input_vtl` and `struct hv_register_assoc`. Used by multiple `mshv_*` compilation units for common hypercall helpers and user-ABI validation.

Risks: `mshv_field_nonzero()` assumes bytewise-zero is the only valid encoding for reserved fields, which is appropriate for ABI policing but must match userspace contracts.

Study notes: this file is intentionally minimal; most driver-wide state lives in `mshv_root.h`.

## `sources/bpf-next/drivers/hv/mshv_common.c`
Purpose: shared Hyper-V hypercall helper implementations plus x86-only sleep/poweroff support used by one or more modules.

Important symbols/configuration: batched register access uses `HV_GET_REGISTER_BATCH_SIZE` and `HV_SET_REGISTER_BATCH_SIZE` derived from hypercall input/output page size. `hv_call_get_vp_registers()` and `hv_call_set_vp_registers()` disable local IRQs, reuse per-CPU hypercall buffers, loop on rep hypercalls, and advance by `hv_repcomp(status)`. `hv_call_get_partition_property()` issues a normal hypercall and returns a single `u64`. Under `CONFIG_X86`, `hv_initialize_sleep_states()` populates `HV_SYSTEM_PROPERTY_SLEEP_STATE` from ACPI S5 data; reboot notifier registration and `hv_machine_power_off()` rely on that state.

Dependencies/integration: uses `hyperv_pcpu_input_arg`/`output_arg`, `hv_do_rep_hypercall()`, `hv_do_hypercall()`, ACPI sleep APIs, reboot notifier APIs, and Hyper-V status conversion helpers. Exports the generic register/property helpers with `EXPORT_SYMBOL_GPL`.

Risks: IRQ disabling scopes are deliberate because per-CPU hypercall pages are reused unsafely if preempted/interrupt-nested. The batched loops trust forward progress via `hv_repcomp(status)`; a malformed success status with zero completions would livelock. Sleep-state init is x86-only and depends on ACPI S5 support being available before notifier use.

Study notes: compare these generic helpers with the richer helpers in `mshv_root_hv_call.c`; the common file only covers operations useful across modules.

## `sources/bpf-next/drivers/hv/mshv_debugfs.c`
Purpose: builds `/sys/kernel/debug/mshv` and exposes Hyper-V stats pages for hypervisor, logical processors, partitions, and VPs.

Important symbols/configuration: root globals track debugfs dentries and mapped stats pages; `NUM_STATS_AREAS` assumes only `SELF` and `PARENT`; stats printers choose `PARENT` values first and fall back to `SELF` when zero for VP/partition data. Mapping helpers call `hv_map_stats_page()` / `hv_unmap_stats_page()` using typed `hv_stats_object_identity` unions. Root-partition-only sections expose hypervisor and logical-processor stats; parent partition stats are always created.

Dependencies/integration: includes `mshv_debugfs_counters.c` directly under `MSHV_DEBUGFS_C`, depends on `mshv_root.h` for partition/VP objects and `is_l1vh_parent()`, and uses online CPU iteration plus `hv_vp_index[idx]` to map parent VPs.

Risks: ownership/lifetime is subtle because `i_private` stores allocated `struct hv_stats_page **` arrays that are reclaimed in remove helpers. Error unwinding is extensive and easy to regress. There is a likely bug in `mshv_debugfs_parent_partition_create()`: partial unwind calls `parent_vp_debugfs_remove(i, parent_vp_stats[i])` using CPU index `i`, while creation used `hv_vp_index[idx]`; if `hv_vp_index` differs from CPU number, unmapping may use the wrong VP index.

Study notes: this file is mostly resource choreography; understanding it requires following `hv_map_stats_page()` semantics, especially the “PARENT may return NULL on older hypervisors” fallback.

## `sources/bpf-next/drivers/hv/mshv_debugfs_counters.c`
Purpose: string tables for naming Hyper-V stats counters when rendering debugfs output.

Important symbols/configuration: defines `hv_hypervisor_counters`, `hv_lp_counters`, `hv_partition_counters`, and `hv_vp_counters` as sparse arrays indexed by hypervisor counter IDs. Many entries are architecture-conditional via `CONFIG_X86_64` / `CONFIG_ARM64`. The file is intentionally included into `mshv_debugfs.c` and guarded by `#ifndef MSHV_DEBUGFS_C`.

Dependencies/integration: tightly coupled to the `struct hv_stats_page->data[]` indexing model and to Hyper-V counter-number assignments. `ARRAY_SIZE(...)` iteration in debugfs show functions depends on the maximum designated index here.

Risks: correctness depends entirely on IDs staying synchronized with hypervisor ABI. Placeholder names indicate reserved/unknown slots still exposed numerically. Because arrays are mutable `char *` rather than `const char *`, accidental writes are theoretically possible, though not shown here.

Study notes: this is pure metadata, but it encodes cross-arch ABI differences worth checking before using stats programmatically.

## `sources/bpf-next/drivers/hv/mshv_eventfd.c`
Purpose: eventfd-backed interrupt injection (`irqfd`) and guest MMIO write notification (`ioeventfd`) for `mshv`, modeled after KVM patterns.

Important symbols/configuration: `mshv_register_irq_ack_notifier()` / `mshv_notify_acked_gsi()` maintain per-partition RCU notifier lists. `mshv_try_assert_irq_fast()` uses shared VP register-page vector injection when Hyper-V/root-scheduler capabilities permit; otherwise `mshv_assert_irq_slow()` issues `hv_call_assert_virtual_interrupt()`. `mshv_irqfd_wakeup()` drains `eventfd`, refreshes routing via seqcount-protected cached LAPIC info, injects interrupts, and handles `EPOLLHUP` teardown. `ioeventfd` paths register Hyper-V doorbells with trigger size/value flags and signal eventfds from interrupt-context callbacks.

Dependencies/integration: depends on `mshv_root.h` partition/VP/routing helpers, Hyper-V interrupt control enums, SRCU/RCU synchronization, eventfd/poll/waitqueue APIs, and doorbell registration via `mshv_register_doorbell()` from SynIC/port code.

Risks: concurrency is dense: `pt_irqfds_lock`, `pt_irq_srcu`, RCU hlist membership, seqcount-protected routing snapshots, and async workqueue shutdown ordering all matter. There is a visible initialization hazard: the x86 resample-level-trigger check in `mshv_irqfd_assign()` examines `irqfd->irqfd_lapic_irq.lapic_control.level_triggered` before `mshv_irqfd_update()` populates it, so the validation may read zeroed state and wrongly reject/accept configurations. `mshv_eventfd_release()` calls `hlist_move_list(&pt->ioeventfds_list, &items)` on an uninitialized local `items`, which is unsafe unless some macro guarantees overwrite semantics; normally a destination head should be initialized first.

Study notes: the fast path is only for specific scheduler/capability combinations; study `mshv_root_main.c` VP dispatch logic together with the fast injection checks.

## `sources/bpf-next/drivers/hv/mshv_eventfd.h`
Purpose: internal declarations for `irqfd`/`ioeventfd` state and APIs.

Important symbols/configuration: `struct mshv_irqfd_resampler` groups irqfds sharing a GSI/resample notifier; `struct mshv_irqfd` stores eventfd contexts, cached guest-routing info, waitqueue/poll hooks, shutdown work, and optional resampler linkage; `struct mshv_ioeventfd` stores address/length/datamatch/doorbell binding. Public helpers initialize/release eventfd state, register/unregister ack notifiers, update irqfd/ioeventfd mappings, and manage the cleanup workqueue.

Dependencies/integration: includes `mshv_root.h` for partition, irq notifier, routing, and user-ABI structures.

Risks: field naming reflects tight coupling to locking rules not restated here; correct use requires following implementation constraints, especially around `seqcount_spinlock_t`, RCU hlist membership, and eventfd lifetime.

Study notes: this header is the bridge between partition core and the eventfd implementation; the actual policy lives in `mshv_eventfd.c`.

## `sources/bpf-next/drivers/hv/mshv_irq.c`
Purpose: guest IRQ routing-table management and translation from user-provided MSI routing entries to internal LAPIC interrupt descriptions.

Important symbols/configuration: `mshv_update_routing_table()` validates GSIs and `address_hi`, allocates a flexible `mshv_girq_routing_table`, enforces one MSI route per GSI, swaps it under `pt_irq_lock` using RCU, then calls `mshv_irqfd_routing_update()` and `synchronize_srcu_expedited()`. `mshv_ret_girq_entry()` safely fetches one routing entry under SRCU. `mshv_copy_girq_info()` decodes vector/APIC ID/interrupt type and arch-specific trigger or asserted bits.

Dependencies/integration: used by partition ioctl handling and irqfd injection paths. Depends on `mshv_root.h` routing structures and tracepoints.

Risks: only `address_hi == 0` MSI routes are accepted, so ABI is intentionally narrow. `mshv_ret_girq_entry()` returns an entry with `guest_irq_num` set but invalid otherwise when routing is absent, relying on callers to honor `girq_entry_valid`. Any mismatch between Hyper-V MSI encoding and the bit extraction in `mshv_copy_girq_info()` would misroute interrupts.

Study notes: this file is small but central to irqfd correctness; pair it with `mshv_eventfd.c` where cached routing snapshots are consumed.

## `sources/bpf-next/drivers/hv/mshv_portid_table.c`
Purpose: global IDR-backed allocation/lookup/free for Hyper-V port IDs used in inter-partition communication, especially doorbells.

Important symbols/configuration: `PORTID_MIN`/`PORTID_MAX`; static global `port_table_idr`; `mshv_portid_alloc()`, `mshv_portid_free()`, and `mshv_portid_lookup()` provide allocation, teardown, and RCU-safe lookup. `mshv_port_table_fini()` drains remaining entries with `kfree_rcu()`.

Dependencies/integration: used by SynIC doorbell registration code. `struct port_table_info` comes from `mshv_root.h` and stores port type plus callback data for doorbells.

Risks: lifetime semantics differ between bulk cleanup (`kfree_rcu`) and single free (`synchronize_rcu(); kfree(info)`), so callers must not retain pointers. Global table means all partitions share one namespace.

Study notes: only doorbell payload is actively used in the visible code, but the union leaves room for message/event/monitor port types.

## `sources/bpf-next/drivers/hv/mshv_regions.c`
Purpose: guest-memory region management for `mshv_root`, including pinned and movable RAM, HMM faulting, Hyper-V GPA map/unmap/share operations, and MMU notifier invalidation.

Important symbols/configuration: region creation sets `hv_map_flags` from `MSHV_SET_MEM_BIT_WRITABLE` / `EXECUTABLE`; chunked processing uses `mshv_chunk_stride()` to opportunistically batch 2M huge-page mappings when backing pages are compound-head PMD folios and the guest range is aligned. `mshv_region_map()`, `unmap()`, `share()`, and `unshare()` all dispatch through `mshv_region_process_range()`. Movable-memory support uses `mmu_interval_notifier`, `hmm_range_fault()`, and on-demand remap after GPA intercepts; pinned memory uses `pin_user_pages_fast(..., FOLL_LONGTERM)`.

Dependencies/integration: relies on `mshv_root.h` region/partition types and Hyper-V GPA/SPA access hypercalls. It is consumed by partition memory mapping and by GPA intercept handling in `mshv_root_main.c`.

Risks: invalidation failures are explicitly “serious” because stale hypervisor mappings to freed pages can crash the host. `mshv_region_destroy()` refuses to proceed if reclaiming shared host access for encrypted partitions fails, intentionally leaking rather than unpinning inaccessible memory. Huge-page batching only supports 2M and returns `-EINVAL` for unsupported compound orders, which can abort range processing rather than gracefully falling back. HMM fault/remap ordering is delicate and depends on sequence retry plus `mreg_mutex`.

Study notes: the key design split is pinned upfront mapping versus movable no-access mapping plus fault-driven population; read this alongside `mshv_handle_gpa_intercept()`.

## `sources/bpf-next/drivers/hv/mshv_root.h`
Purpose: core internal header for the `mshv_root` module, defining partition/VP/region/IRQ/doorbell state and all major internal interfaces.

Important symbols/configuration: Hyper-V version guardrails `MSHV_HV_MIN_VERSION`/`MAX_VERSION`; `MSHV_MAX_VPS` and partition hash size; `struct mshv_vp` contains mapped Hyper-V state pages, stats pages, and run-state flags for scheduler interaction; `struct mshv_partition` owns memory regions, VP array, IRQ routing/SRCU state, eventfd lists, async hypercall completion state, and debugfs dentries; `struct mshv_mem_region` is refcounted and can be pinned, movable, or MMIO.

Dependencies/integration: includes uapi `linux/mshv.h`, mmu-notifier support, and trace headers. It declares the full set of Hyper-V hypercall wrappers, SynIC functions, port-table APIs, stats mapping, region helpers, and debugfs hooks consumed across the driver.

Risks: this header exposes many shared invariants only implicitly: partition lifetime is refcount+RCU based, routing mixes mutex/SRCU/spinlock domains, and some comments document important ABI constraints such as “one async hypercall in flight per partition.”

Study notes: use this as the structural map for the whole subsystem; the data layout here explains most cross-file interactions.

## `sources/bpf-next/drivers/hv/mshv_root_hv_call.c`
Purpose: bulk of the Hyper-V hypercall wrapper layer for partition/VP/port/stats/memory management used by the `mshv_root` module.

Important symbols/configuration: batching constants are derived from `HV_HYP_PAGE_SIZE`. Creation/init/finalize/delete partition helpers loop on `hv_result_needs_memory()` and satisfy deposits via `hv_deposit_memory()`. GPA map/unmap logic supports 2M large pages via `HV_MAP_GPA_LARGE_PAGE` / `HV_UNMAP_GPA_LARGE_PAGE`, unmapping partial work on failure. VP state getters/setters support either PFN-backed page lists or inline byte payloads with variable-header hypercall encoding. Stats-page mapping supports both legacy `HVCALL_MAP_STATS_PAGE` and overlay-GPFN `HVCALL_MAP_STATS_PAGE2` when `mshv_use_overlay_gpfn()` is true. Port helpers cover create/delete/connect/disconnect/notify-empty.

Dependencies/integration: uses per-CPU hypercall input/output pages from core Hyper-V support, `mshv_root.vmm_caps`, and many Hyper-V ABI structs from `hvhdk.h`. Called extensively from partition, VP, debugfs, SynIC, and region-management code.

Risks: many wrappers assume hypercall status progresses via rep counts; incorrect `hv_repcomp()` handling would silently truncate or loop. Large-page conversions shift page counts and indices, so alignment bugs would corrupt mappings. Overlay-GPFN paths allocate/free pages in Linux and depend on hypervisor support matching `vmm_caps`. `hv_call_map_stats_page()` intentionally treats `HV_STATUS_INVALID_PARAMETER` for PARENT area as a compatibility fallback, which callers must understand.

Study notes: this file encodes most ABI details. Compare `hv_call_map_stats_page()` versus `hv_call_map_stats_page2()` and `hv_map_vp_state_page()` overlay logic when studying L1VH/root-partition differences.

## `sources/bpf-next/drivers/hv/mshv_root_main.c`
Purpose: main `mshv_root` module implementation exposing `/dev/mshv`, partition and VP file descriptors, userspace ioctls, memory mapping, scheduling/dispatch logic, and module init/exit.

Important symbols/configuration: registers `miscdevice mshv_dev` named `"mshv"`; only a curated set of passthrough hypercalls is allowed, with a stricter subset when targeting `HV_PARTITION_ID_SELF`. Partitions are created from ioctl flags translated to Hyper-V creation/isolation properties; VPs are created with mapped intercept/register/GHCB pages and stats pages. Memory regions are classified as MMIO, pinned, or movable; movable mappings start as `HV_MAP_GPA_NO_ACCESS` and are populated on GPA intercept. Two execution paths exist for `MSHV_RUN_VP`: hypervisor scheduler (`mshv_run_vp_with_hyp_scheduler()`) and root scheduler (`mshv_run_vp_with_root_scheduler()` / `HVCALL_DISPATCH_VP`), both coordinating explicit/intercept suspend state. Module init validates environment, initializes SynIC, VMM caps, scheduler type, debugfs, irqfd cleanup WQ, and installs `mshv_isr`.

Dependencies/integration: this is the integration hub for nearly every other file: eventfd, IRQ routing, regions, debugfs, SynIC, hypercall wrappers, stats, and tracepoints. It also consumes Linux anon inode, mmap, cpuhotplug, notifier, and Hyper-V core helpers.

Risks: lifetime and teardown are intricate. `destroy_partition()` depends on refcount reaching zero and conditionally drains VP signals before removal. A visible cleanup bug exists in `mshv_partition_ioctl_initialize()`: on debugfs creation failure it calls `hv_call_finalize_partition()` then `hv_call_withdraw_memory()`, but the label name `finalize_partition` suggests confusion and there is no rollback of any later partially created state beyond those calls. More serious, `mshv_ioctl_passthru_hvcall()` allows only hypercalls whose input begins with a `u64 partition_id`; that assumption is critical and manually curated. Scheduling paths are race-prone by nature, especially around suspend, signal draining, and root-scheduler blocked/dispatched flags.

Study notes: this file is best read in slices: device/ioctl plumbing, partition lifecycle, VP run loop, memory-region handling, and module initialization. The root-scheduler path depends heavily on stats-page counter `HV_VP_COUNTER_ROOT_DISPATCH_THREAD_BLOCKED`.

## `sources/bpf-next/drivers/hv/mshv_synic.c`
Purpose: SynIC setup and interrupt handling for `mshv_root`, including intercept messages, scheduler wakeups, doorbell delivery, and async hypercall completion.

Important symbols/configuration: per-CPU `struct hv_synic_pages` caches remapped SynIC message/event/event-ring pages. `mshv_isr()` reads the interception SINT message slot and dispatches to doorbell, scheduler, async-completion, or intercept handlers, then acks with `HV_MSR_EOM` when handled. Doorbells consume queued port IDs from event rings via `synic_event_ring_get_queued_port()`. Scheduler messages support both bitset and pair encodings to `kick_vp()` waiters. CPU hotplug hooks program `SIMP`, `SIEFP`, `SIRBP`, two SINTs, and `SCONTROL`. ARM64 fallback code can derive a Linux IRQ for the reserved SINT vector when `HYPERVISOR_CALLBACK_VECTOR` is absent.

Dependencies/integration: relies on `mshv_partition_find()`, port-table lookup, VP wake queues, eventfd ack notifiers, Hyper-V MSR helpers, CPU hotplug, reboot notifiers, and the Hyper-V handler registration installed in `mshv_root_main.c`.

Risks: interrupt handling assumes partition/VP objects stay valid under RCU; incorrect teardown ordering would be catastrophic. `mshv_intercept_isr()` trusts `HVMSG_OPAQUE_INTERCEPT` and directly indexes `partition->pt_vp_array[vp_index]`. SynIC page remapping via `memremap()`/`memunmap()` is per-CPU and tied to CPUHP state; failures mid-init require precise rollback. `synic_event_ring_get_queued_port()` uses manual ring state manipulation and memory barriers, so off-by-one or ordering bugs would drop notifications.

Study notes: pair this with `mshv_portid_table.c` and `mshv_eventfd.c` for doorbells, and with `mshv_root_main.c` for how `kick_vp()` drives VP run-loop wakeups.

## `sources/bpf-next/drivers/hv/mshv_trace.c`
Purpose: compilation unit that instantiates tracepoints declared in `mshv_trace.h`.

Important symbols/configuration: only `#define CREATE_TRACE_POINTS` and include of `mshv_trace.h`.

Dependencies/integration: required by Linux tracepoint infrastructure so the macros in the header generate definitions once.

Risks: minimal; build correctness depends on this file being compiled exactly once.

Study notes: all actual event schemas are in `mshv_trace.h`.

## `sources/bpf-next/drivers/hv/mshv_trace.h`
Purpose: tracepoint declarations for major `mshv` lifecycle, hypercall, VP execution, memory, ioeventfd, routing, and GPA intercept events.

Important symbols/configuration: `TRACE_SYSTEM mshv`, include path/file overrides for out-of-tree placement under `drivers/hv`, and a broad event set such as `mshv_create_partition`, `mshv_hvcall_dispatch_vp`, `mshv_map_user_memory`, `mshv_assign_ioeventfd`, and `mshv_handle_gpa_intercept`. Several tracepoints encode pointers or decoded access-type characters for easier analysis.

Dependencies/integration: used throughout the driver via `trace_mshv_*` calls. Depends on types from `hyperv/hvhdk.h` and `mshv_root.h`-visible structs referenced in fields.

Risks: trace event fields must stay synchronized with call sites and struct types. Pointer-valued fields can aid debugging but are not stable identifiers. Because the header includes `<trace/define_trace.h>` outside the include guard, build inclusion order matters as usual for kernel trace headers.

Study notes: this file is useful as an index of important state transitions and failure points in the subsystem.

## `sources/bpf-next/drivers/hv/mshv_vtl.h`
Purpose: userspace-facing run-structure definition for VTL-related execution context exchange.

Important symbols/configuration: `struct mshv_vtl_run` contains a cancel field, return-action size, fixed-size exit message buffer, a union holding either `struct mshv_vtl_cpu_context` or 1024 bytes of reserved growth space, and a fixed-size return-actions buffer. Header uses `GPL-2.0 WITH Linux-syscall-note`, signaling UAPI intent.

Dependencies/integration: depends on `linux/mshv.h` for `MSHV_MAX_RUN_MSG_SIZE` and `struct mshv_vtl_cpu_context`, and on fixed-width Linux types.

Risks: this is ABI surface. Buffer sizes and reserved area are compatibility-critical, and any layout change would affect userspace. The reserved union suggests planned extensibility but also means consumers must honor `vtl_ret_action_size` rather than assuming full-buffer validity.

Study notes: no implementation is shown here, so only the data contract is visible.
