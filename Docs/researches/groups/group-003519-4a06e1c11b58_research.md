## `sources/bpf-next/drivers/xen/events/events_base.c`
Purpose: core Xen event-channel to Linux IRQ bridge. It owns dynamic `irq <-> evtchn` mapping, IRQ type bookkeeping (`IRQT_PIRQ/VIRQ/IPI/EVTCHN`), chip registration, CPU affinity, suspend/resume rebinding, and late-EOI handling.

Important symbols/configuration:
- `struct irq_info` is the central per-IRQ object: type, evtchn, bound CPU, refcounting, PIRQ metadata, late-EOI state, masking reasons, and xenbus linkage.
- `evtchn_to_irq`, `virq_to_irq`, `ipi_to_irq`, `ipi_to_evtchn`, `legacy_info_ptrs` implement the various lookup paths.
- Module params `xen.event_loop_timeout`, `xen.event_eoi_delay`, and `xen.fifo_events` tune event loop timeout, deferred EOI delay, and FIFO-vs-2level ABI selection.
- IRQ chips `xen_dynamic_chip`, `xen_lateeoi_chip`, `xen_pirq_chip`, `xen_percpu_chip` encode Linux IRQ semantics for different Xen event types.

Dependencies:
- Heavy reliance on Xen hypercalls (`EVTCHNOP_*`, `PHYSDEVOP_*`, `HVMOP_*`, `VCPUOP_send_nmi`) and Xenbus device accounting.
- Calls ABI-specific hooks from `events_internal.h` via `evtchn_ops`; actual event transport comes from `events_fifo.c` or the 2-level backend.
- Tied into Linux IRQ core, CPU hotplug, RCU workqueues, and per-CPU state.

Integration role:
- Exported API surface for most Xen interrupt consumers: `bind_evtchn_*`, `bind_virq_*`, `bind_ipi_*`, `notify_remote_via_irq`, `xen_irq_lateeoi`, `xen_evtchn_do_upcall`, `xen_irq_resume`, `xen_set_irq_priority`, `evtchn_get/put`.
- `xen_init_IRQ()` selects the event-channel ABI, masks all ports initially, sets callback vectors/PCI IRQ bootstrap on x86, and initializes EOI bookkeeping.

Risks:
- Concurrency is delicate: lock hierarchy is explicit, but code mixes mutexes, descriptor locks, per-CPU locks, raw spinlocks, and RCU.
- Late-EOI logic depends on `is_active`, `irq_epoch`, delayed work ordering, and affinity changes; regressions here can cause dropped or repeated interrupts.
- Resume/rebind paths assume mappings are rebuilt in a precise order.
- PIRQ behavior depends on hypervisor semantics (`PIRQ_NEEDS_EOI`, shareability, MSI group rules), so backend/version differences matter.

Study notes:
- Follow lifecycle paths: `xen_irq_init()` -> `xen_irq_info_*_setup()` -> chip handler callbacks -> `__unbind_from_irq()` / `xen_free_irq()`.
- For interrupt delivery, read `handle_irq_for_port()` and `xen_evtchn_do_upcall()` together with the ABI backend’s `handle_events`.
- For deferred completion behavior, trace `lateeoi_ack_dynirq()` / `xen_irq_lateeoi_locked()` / `xen_irq_lateeoi_worker()`.

## `sources/bpf-next/drivers/xen/events/events_fifo.c`
Purpose: FIFO-based Xen event-channel ABI backend. It implements the `evtchn_ops` methods used by `events_base.c` for setup, masking, pending-bit manipulation, event queue consumption, resume, and per-CPU init/deinit.

Important symbols/configuration:
- `event_array[]` stores per-port `event_word_t` state pages; `event_array_pages` tracks currently expanded pages.
- Per-CPU `cpu_control_block` and `cpu_queue.head[]` mirror Xen FIFO queue control structures.
- Bit helpers `BM()` / `EVTCHN_FIFO_BIT()` handle alignment differences on 64-bit vs 32-bit hosts.
- `evtchn_fifo_setup()` grows the shared event array lazily via `EVTCHNOP_expand_array`.

Dependencies:
- Xen FIFO ABI constants/types from `event_channel.h` and `struct evtchn_fifo_control_block`.
- Hypercalls `EVTCHNOP_init_control`, `EVTCHNOP_expand_array`, `EVTCHNOP_unmask`.
- Calls back into common dispatch via `handle_irq_for_port()`.

Integration role:
- Selected at boot by `xen_init_IRQ()` when `xen_fifo_events` remains enabled.
- Supplies queue draining through `evtchn_fifo_handle_events()`, which is what the generic upcall loop invokes through `evtchn_ops->handle_events`.

Risks:
- Pending/masked/busy/link bits are updated locklessly with cmpxchg; ordering bugs would corrupt queue state.
- `evtchn_fifo_unmask()` requires interrupts disabled and falls back to a hypercall if the port is pending.
- Resume resets `event_array_pages` but reuses old pages; correctness depends on later re-expansion during rebinding.

Study notes:
- Read `consume_one_event()` and `__evtchn_fifo_handle_events()` first; that is the actual dequeue path.
- Compare `clear_masked_cond()` with the ABI comment: it intentionally preserves pending events while clearing `MASKED`.
- `bind_to_cpu` is a no-op here, so CPU targeting is effectively managed by Xen control blocks, not backend-local software state.

## `sources/bpf-next/drivers/xen/events/events_internal.h`
Purpose: internal abstraction layer between generic event-channel/IRQ logic and the specific event ABI implementation.

Important symbols/configuration:
- `struct evtchn_ops` defines the backend contract: channel limits, per-port setup/remove/bind, pending/mask ops, event consumption, resume, and per-CPU lifecycle hooks.
- Inline wrappers (`xen_evtchn_port_setup`, `mask_evtchn`, `xen_evtchn_handle_events`, etc.) hide backend selection behind `evtchn_ops`.
- Declares `xen_evtchn_2l_init()` and `xen_evtchn_fifo_init()` bootstrap entry points.

Dependencies:
- Depends on Xen event channel types and the shared `struct evtchn_loop_ctrl` defined in the base implementation.
- Global `evtchn_ops` is provided by `events_base.c` and set by backend init.

Integration role:
- This header is the seam that lets `events_base.c` stay ABI-agnostic.
- Any new event ABI must satisfy this interface.

Risks:
- `remove` and `resume` are optional hooks, so callers must tolerate NULL behavior.
- Because wrappers are thin, semantic mismatches between backends are not normalized here.

Study notes:
- The header is small but central; it explains exactly what `events_base.c` expects from FIFO/2-level implementations.
- Useful checklist when tracing any event-channel operation: generic code always eventually lands in one of these hooks.

## `sources/bpf-next/drivers/xen/evtchn.c`
Purpose: `/dev/xen/evtchn` userspace interface for binding event channels, receiving notifications through a ring, re-enabling late-EOI channels, and issuing control ioctls.

Important symbols/configuration:
- `struct per_user_data` owns one file descriptor’s rb-tree of bound ports, notification ring, wake queues, async signaling state, and optional domain restriction.
- `struct user_evtchn` tracks one userspace-bound port plus enable/unbind state.
- `evtchn_interrupt()` disables the logical port until userspace writes it back for re-enable, then queues the port number into the ring.
- Ioctls cover bind/unbind/static bind/notify/reset/restrict-domid operations.

Dependencies:
- Uses exported event APIs from the event core: `bind_evtchn_to_irqhandler_lateeoi`, `evtchn_make_refcounted`, `irq_from_evtchn`, `xen_irq_lateeoi`, `unbind_from_irqhandler`.
- Hypercalls directly create channels (`EVTCHNOP_bind_virq`, `bind_interdomain`, `alloc_unbound`).
- Linux miscdevice, poll/fasync, rb-tree, and waitqueue infrastructure.

Integration role:
- Kernel-to-userspace event demux path for tools and daemons that need raw event-channel access instead of in-kernel drivers.
- Late-EOI mode is used so userspace explicitly re-arms delivery by writing ports back.

Risks:
- Ring overflow sets a sticky error and stops normal reads until reset.
- `enabled`/`unbinding` are manipulated across IRQ and userspace contexts; correctness depends on `bind_mutex` and ring locks.
- `restrict_domid` is a security control; any bypass would expose cross-domain channel creation.

Study notes:
- The user-visible protocol is simple: bind via ioctl, `read()` port numbers, `write()` those ports back to re-enable.
- The rb-tree only indexes by port; file offset/ring state are separate concerns.

## `sources/bpf-next/drivers/xen/features.c`
Purpose: populate the guest-visible Xen feature bitmap and enforce a few minimum PV capabilities.

Important symbols/configuration:
- Global `u8 xen_features[]` stores `XENFEAT_NR_SUBMAPS * 32` bits and is exported.
- `xen_setup_features()` loops over `XENVER_get_features` submaps and marks each bit.
- `chk_required_feature()` panics if mandatory PV features are absent.

Dependencies:
- Hypercall `HYPERVISOR_xen_version(XENVER_get_features, ...)`.
- Xen mode helpers like `xen_pv_domain()` and feature-test macro `xen_feature()`.

Integration role:
- Feeds the rest of the Xen subsystem with cached feature availability.
- Early boot validation for PV guests.

Risks:
- Missing required PV features causes `panic()`, so this is a hard compatibility gate.
- Partial submap fetch stops at first failure; later bits remain default-zero.

Study notes:
- Very small file; the main value is knowing `xen_features` is a cached bitmap, not an on-demand hypercall path.

## `sources/bpf-next/drivers/xen/gntalloc.c`
Purpose: `/dev/xen/gntalloc` userspace allocator for grant references backed by kernel pages, including mmap exposure and optional unmap notifications.

Important symbols/configuration:
- `struct gntalloc_gref` is the per-grant object: page, file-local offset, user count, grant ref id, unmap notification config.
- Global `limit` module param caps total outstanding allocations.
- `add_grefs()` allocates pages, grants foreign access, and attaches entries both globally and to the file.
- `gntalloc_ioctl_unmap_notify()` configures clear-byte and/or event-channel notifications for teardown.

Dependencies:
- Grant-table API: `gnttab_grant_foreign_access`, `gnttab_end_foreign_access`, `gnttab_free_grant_reference`.
- Event-channel refcount helpers `evtchn_get/put`.
- Linux miscdevice, mmap/vma ops, and page insertion.

Integration role:
- Producer side of Xen grant sharing for userspace: create sharable pages locally, hand grant refs to a peer, then map them locally with `mmap`.
- Complements `/dev/xen/gntdev`, which consumes foreign grants.

Risks:
- Global `gref_list` and `gref_size` enforce quota, but grants can remain pinned by remote domains after local users disappear; cleanup is deferred to later operations.
- Unmap notifications must manage event-channel references carefully; the code explicitly acquires the new ref before dropping the old one.
- `find_grefs()` assumes contiguous `file_index` layout within the file’s list.

Study notes:
- Important lifecycle split: allocation/grant creation happens in ioctl, local access happens later in `mmap`.
- `users` counts both file ownership and VMA mappings; releasing a file does not necessarily free the underlying grant immediately.

## `sources/bpf-next/drivers/xen/gntdev-common.h`
Purpose: shared type definitions for the grant-mapping device and its dma-buf extension.

Important symbols/configuration:
- `struct gntdev_priv` holds per-file map lists, map lock, copy-batch pool, optional DMA allocation device, and optional dma-buf private state.
- `struct gntdev_grant_map` is the core mapping object: grant descriptors, map/unmap ops, pages, notifier state, users/live-grants counters, and optional DMA-backed allocation metadata.
- `struct gntdev_unmap_notify` stores clear-byte/send-event teardown behavior.

Dependencies:
- Linux MM/VMA/MMU notifier types.
- Xen grant-table op structures and event-channel types.

Integration role:
- Shared ABI between `gntdev.c` and `gntdev-dmabuf.c`.
- Encodes the state machine for both imported grant mappings and exported DMA-backed grant memory.

Risks:
- `struct gntdev_grant_map` is large and multi-purpose; fields are conditionally valid depending on PV/HVM and DMA modes.
- `being_removed` and `live_grants` indicate unmap concurrency is a first-class concern.

Study notes:
- Treat this header as the schema for `gntdev.c`; nearly every major function mutates `gntdev_grant_map`.

## `sources/bpf-next/drivers/xen/gntdev-dmabuf.c`
Purpose: dma-buf import/export support layered on top of `gntdev`, allowing grant-backed memory to cross the Linux dma-buf ecosystem.

Important symbols/configuration:
- `struct gntdev_dmabuf` represents either an exported or imported dma-buf, with a tagged union for export (`kref`, `map`) vs import (`refs`, `sgt`, `attach`) state.
- `struct gntdev_dmabuf_priv` owns exported/imported buffer lists and wait objects, plus a held file reference so the parent gntdev context survives external dma-buf users.
- Export path: `dmabuf_exp_from_refs()` -> `gntdev_map_grant_pages()` -> `dmabuf_exp_from_pages()` -> `dma_buf_export`.
- Import path: `dmabuf_imp_to_refs()` attaches to a foreign dma-buf, maps its SG table, derives GFNs from DMA addresses, and grants foreign access refs.

Dependencies:
- Linux dma-buf core, SG APIs, DMA mapping APIs.
- `gntdev` map management helpers and Xen grant-table allocation/access functions.
- Disabled for PV domains in export-from-refs ioctl (`xen_pv_domain()` check).

Integration role:
- Extends `/dev/xen/gntdev` IOCTL surface with zero-copy sharing to/from other kernel subsystems and devices.
- Bridges Xen grants and dma-buf FDs in both directions.

Risks:
- Import logic assumes SG DMA addresses can be translated back to GFNs for the special Xen DMA device model; this is not generic DMA behavior.
- Reference lifetimes are subtle: exported buffers hold file refs, maps, krefs, and optional waiter objects.
- `unmap_dma_buf` is intentionally deferred to `detach`; misuse by callers expecting immediate unmap semantics could be surprising.

Study notes:
- Separate export/import mental models; the file mixes both.
- The wait-for-release feature is implemented entirely in software via `completion` objects tied to exported buffer destruction.

## `sources/bpf-next/drivers/xen/gntdev-dmabuf.h`
Purpose: narrow header for the dma-buf extension API exposed from `gntdev-dmabuf.c`.

Important symbols/configuration:
- Declares `gntdev_dmabuf_init/fini`.
- Declares four ioctl helpers for export-from-refs, export-wait-released, import-to-refs, and import-release.

Dependencies:
- Depends on Xen userspace ABI types from `<xen/gntdev.h>` and forward declarations from `gntdev-common.h`.

Integration role:
- Optional extension included by `gntdev.c` under `CONFIG_XEN_GNTDEV_DMABUF`.

Risks:
- Minimal header; correctness depends entirely on paired implementation and compile-time config.

Study notes:
- Useful as a map of the extra ioctl surface without reading the whole implementation.

## `sources/bpf-next/drivers/xen/gntdev.c`
Purpose: `/dev/xen/gntdev` userspace consumer for foreign grant references, with mmap support, unmap notifications, grant-copy hypercalls, optional DMA-backed maps, and optional dma-buf bridging.

Important symbols/configuration:
- `struct gntdev_grant_map` objects are created by `gntdev_alloc_map()` and tracked in `priv->maps`.
- `gntdev_map_grant_pages()` performs actual map hypercalls and sets up kernel/user mappings differently for PV vs non-PV guests.
- `gntdev_put_map()` is the main teardown/refcounting path; it can trigger async unmap and final free.
- `gntdev_ioctl_grant_copy()` batches `GNTTABOP_copy` operations using a reusable `gntdev_copy_batch`.

Dependencies:
- Grant-table APIs for page alloc/free, map/unmap, async unmap, copy, and foreign P2M mapping.
- Event-channel refs for unmap notification.
- MMU interval notifiers for PV mappings whose PTE addresses are passed to the hypervisor.
- Optional `gntdev-dmabuf.c` hooks under `CONFIG_XEN_GNTDEV_DMABUF`.

Integration role:
- Main userspace endpoint for mapping foreign grants into a process address space.
- Also acts as the common grant-map allocator used by the dma-buf export path.

Risks:
- PV mapping path is intricate: notifier insertion, `apply_to_page_range`, kernel map ops, and unmap invalidation all must stay aligned.
- Async unmap depends on page refcounts dropping to 1 before hypervisor unmap; leaks or long pins delay teardown.
- `in_use`/`users`/`live_grants`/`being_removed` encode different concurrency concerns and are easy to misread.
- `gntdev_copy` pins user pages and mixes local/foreign endpoints; validation is careful but high-risk.

Study notes:
- Read by workflow: `IOCTL_GNTDEV_MAP_GRANT_REF` only records grant refs; the actual hypervisor mapping happens at `mmap` time.
- For teardown behavior, trace `gntdev_put_map()` -> `unmap_grant_pages()` -> `__unmap_grant_pages_done()`.

## `sources/bpf-next/drivers/xen/grant-dma-iommu.c`
Purpose: dummy IOMMU driver whose only job is to let Xen grant-DMA devices reuse generic Linux IOMMU DT bindings.

Important symbols/configuration:
- `grant_dma_iommu_ops` only implements `.probe_device`, returning `-ENODEV`.
- Matches DT node `compatible = "xen,grant-dma"`.
- Registers/unregisters an `iommu_device` on platform probe/remove.

Dependencies:
- Linux IOMMU core, OF, platform driver model.

Integration role:
- Enables DT descriptions that point frontend devices at a “grant-dma IOMMU” so `grant-dma-ops.c` can infer backend domids from standard `iommus`/`iommu-map` properties.

Risks:
- This is intentionally a stub; it does not isolate or translate anything.
- Misunderstanding it as a functional IOMMU would be a design error.

Study notes:
- Read together with `grant-dma-ops.c`; alone it looks pointless, but it supplies the DT anchor those ops consume.

## `sources/bpf-next/drivers/xen/grant-dma-ops.c`
Purpose: special DMA mapping ops for Xen frontends, representing grant refs as DMA addresses so backends can access guest memory through grant-table permissions.

Important symbols/configuration:
- `struct xen_grant_dma_data` stores backend domid and a permanent `broken` flag if grant teardown fails.
- `XEN_GRANT_DMA_ADDR_OFF` marks DMA addresses that are actually encoded grant refs.
- `xen_grant_dma_alloc/free` and `xen_grant_dma_map_phys/unmap_phys` grant or revoke access page-by-page.
- `xen_grant_init_backend_domid()` infers the backend domid from DT `iommus`/`iommu-map`, or falls back to dom0 in some non-initial-domain cases.

Dependencies:
- Xen grant-table alloc/free/access APIs.
- Linux DMA-map ops, SG APIs, OF, PCI, and virtio helpers.
- Device-private metadata stored in a global xarray keyed by `struct device *`.

Integration role:
- Installed onto frontend devices by `xen_grant_setup_dma_ops()`, reached through `xen_virtio_restricted_mem_acc()`.
- Acts like a software IOMMU: backends receive grant refs instead of physical DMA bus addresses.

Risks:
- If `gnttab_end_foreign_access_ref()` fails during unmap/free, device is marked permanently broken and future mappings fail.
- Only supports a 64-bit DMA mask (`dma_supported`).
- Address encoding assumes consumers know the top-bit convention and Xen page granularity.

Study notes:
- The distinction between `alloc/free` and `map_phys/unmap_phys` mirrors the Linux DMA API split between owned DMA buffers and transient mappings.
- The DT lookup path is key: this file’s runtime behavior depends heavily on firmware/device-tree metadata.

## `sources/bpf-next/drivers/xen/grant-table.c`
Purpose: Xen grant-table core implementation: grant ref allocation/freeing, grant table version negotiation/mapping, foreign-access entry management, grant page helpers, map/unmap hypercall helpers, and deferred cleanup.

Important symbols/configuration:
- `gnttab_interface` abstracts v1 vs v2 grant table layout/ops; `gnttab_request_version()` selects one based on address width or boot param `version`.
- Free-list management is split between linked-list state (`gnttab_free_head`, `gnttab_last_free`, `gnttab_free_tail_ptr`) and `gnttab_free_bitmap` for fast contiguous allocation.
- Deferred teardown uses `deferred_list` and `deferred_timer` when a grant is still in use by a foreign domain.
- Optional DMA page helpers under `CONFIG_XEN_GRANT_DMA_ALLOC` allocate DMA memory, scrub it, adjust Xen reservation state, and mark pages private.

Dependencies:
- Xen hypercalls for grant-table ops, memory reservation, and architecture-specific grant-table mapping hooks.
- Balloon/unpopulated-page helpers, P2M manipulation, async work/timers, and page-private metadata.

Integration role:
- Foundational subsystem used by `gntalloc`, `gntdev`, grant-DMA ops, platform PCI bootstrap, and likely other Xen frontend/backend drivers outside this subset.
- Handles both issuing grant refs and mapping foreign refs.

Risks:
- Free-list/bitmap invariants are subtle, especially for contiguous grant sequences used by virtio/grant-DMA paths.
- Deferred cleanup can leak grant refs if allocation for deferred tracking fails.
- PV vs HVM vs auto-translated modes take different frame-mapping paths.
- Async unmap retries based on page refcounts; prolonged pins can stall cleanup indefinitely.

Study notes:
- Break the file into layers: grant-ref allocator, entry update/end-access ops, grant-table frame setup, page helpers, map/unmap helpers.
- The comments around free-list/tail-pointer maintenance are important; sequential allocation is a first-class optimization target.
- `gnttab_map_refs()` and `gnttab_unmap_refs_async()` are the main APIs most higher layers care about.

## `sources/bpf-next/drivers/xen/manage.c`
Purpose: reacts to Xenstore control requests for shutdown/reboot/suspend/sysrq and coordinates guest suspend/resume sequencing.

Important symbols/configuration:
- `shutting_down` suppresses duplicate requests.
- `shutdown_handlers[]` maps Xenstore strings (`poweroff`, `halt`, `reboot`, optionally `suspend`) to callbacks and advertised `feature-*` nodes.
- `xen_suspend()` / `do_suspend()` coordinate freezer, PM core, xenstore, arch hooks, grant table suspend/resume, IRQ/timer resume, and resume notifier callbacks.
- `xen_resume_notifier` lets other subsystems hook guest resume.

Dependencies:
- Xenbus watch/transaction APIs, suspend hypercall, grant-table suspend/resume, IRQ/timer resume, console/xenstore suspend/resume, PM freezer/syscore layers.
- Optional SysRq path under `CONFIG_MAGIC_SYSRQ`.

Integration role:
- Guest management plane endpoint for external toolstack commands.
- Initializes via `subsys_initcall(xen_setup_shutdown_event)` after xenstore notifier registration.

Risks:
- Suspend flow is ordering-sensitive; failures in freezer/PM/xenstore paths must unwind correctly.
- Shutdown requests are acknowledged in xenstore transactionally; partial failures can desynchronize guest/toolstack expectations.
- `shutting_down` is global and coarse; overlapping control requests are intentionally discarded.

Study notes:
- The xenstore watch callbacks are the entry points; everything else is helper logic.
- For resume sequencing, trace `do_suspend()` around `stop_machine(xen_suspend, ...)`.

## `sources/bpf-next/drivers/xen/mcelog.c`
Purpose: dom0-only Xen machine-check log collector exposing `/dev/mcelog` and draining Xen MCA queues via a VIRQ.

Important symbols/configuration:
- `xen_mcelog` is the exported userspace buffer with fixed `XEN_MCE_LOG_LEN`.
- `bind_virq_for_mce()` fetches physical CPU metadata and binds `VIRQ_MCA`.
- `xen_mce_work_fn()` drains urgent then non-urgent MCA queues and wakes pollers.
- `convert_log()` translates Xen `mc_info` structures into Linux `struct xen_mce` records.

Dependencies:
- Xen MCA hypercall interface (`HYPERVISOR_mca`), VIRQ binding, and CPU topology info from MCA queries.
- Linux miscdevice, poll, CAP_SYS_ADMIN gating for ioctls.

Integration role:
- Tooling/ops bridge for machine-check diagnostics in dom0.
- Interrupts are serviced asynchronously via workqueue, not directly in the VIRQ handler.

Risks:
- Fixed-size log drops new entries on overflow and sets a flag.
- Conversion assumes the expected `mc_info` record layout and successful APIC-ID match against fetched physical CPU data.
- Only supports full-buffer reads currently.

Study notes:
- The file has two separable halves: `/dev/mcelog` character device plumbing and MCA queue fetch/translation.
- `convert_log()` is the format translation hotspot.

## `sources/bpf-next/drivers/xen/mem-reservation.c`
Purpose: thin helpers around Xen memory reservation hypercalls plus PV VA/P2M remapping helpers for pages whose machine assignment changes.

Important symbols/configuration:
- Global `xen_scrub_pages` core param controls page scrubbing policy default.
- `xenmem_reservation_increase()` wraps `XENMEM_populate_physmap`; `xenmem_reservation_decrease()` wraps `XENMEM_decrease_reservation`.
- Under `CONFIG_XEN_HAVE_PVMMU`, `__xenmem_reservation_va_mapping_update/reset()` rewrites VA mappings and phys-to-machine entries page-by-page.

Dependencies:
- Xen memory hypercalls and Xen PFN/page-granularity conventions.
- PV MMU support and `HYPERVISOR_update_va_mapping`.

Integration role:
- Used by grant-table DMA allocation code to hand pages out of and back into Xen reservations while preserving guest mappings.

Risks:
- Assumes Xen and Linux page granularity match in PV MMU helpers (`BUILD_BUG_ON`).
- Reservation APIs require different frame-number semantics: increase takes Xen-PFN-based PFNs, decrease takes GFNs.

Study notes:
- Small file; main thing to remember is that “increase” and “decrease” expect different address-space interpretations.

## `sources/bpf-next/drivers/xen/pci.c`
Purpose: registers/unregisters PCI devices with the Xen hypervisor, reports MMCONFIG reservations, exposes device reset notification, and optionally tracks domain ownership in dom0.

Important symbols/configuration:
- `xen_add_device()` and `xen_remove_device()` choose among newer segment-aware physdev ops and older legacy/extfn paths.
- `pci_seg_supported` is runtime-downgraded if the newer PCI-segment hypercall interface returns `-ENOSYS`.
- `xen_reset_device()` notifies Xen of FLR-style reset.
- Under `CONFIG_XEN_DOM0`, a small owner registry maps `pci_dev` to domain ids.

Dependencies:
- Xen physdev hypercalls, Linux PCI core/notifier APIs, and optional ACPI NUMA/PXM lookup.
- MMCONFIG reporting depends on `pci_mmcfg_list` and x86 MMCONFIG support.

Integration role:
- Ensures Xen knows about PCI topology changes relevant to passthrough and MSI/MSI-X behavior.
- Hooks into PCI bus notifications at `arch_initcall`.

Risks:
- Segment handling is constrained by 16-bit hypercall ABI fields.
- Fallback behavior differs for ARI devices and SR-IOV VFs.
- Failure to notify Xen is non-fatal but may break passthrough/MSI functionality.

Study notes:
- Read `xen_add_device()` carefully; most complexity is compatibility handling across hypervisor interfaces and PCI topologies.
- The owner-tracking list is independent from hypervisor registration.

## `sources/bpf-next/drivers/xen/pcpu.c`
Purpose: dom0 physical-CPU management interface. It mirrors Xen physical CPU state into a custom bus with per-CPU `online` sysfs knobs and reacts to Xen `VIRQ_PCPU_STATE`.

Important symbols/configuration:
- `struct pcpu` stores Xen CPU id, ACPI id, flags, and embedded `struct device`.
- `online` sysfs attribute calls `XENPF_cpu_online/offline`.
- `xen_sync_pcpus()` queries `XENPF_get_cpuinfo` for all present CPUs and creates/removes/updates `pcpu` devices.
- `xen_pcpu_subsys` provides the sysfs namespace.

Dependencies:
- Xen platform ops and VIRQ binding.
- Linux device model, custom bus registration, workqueue.
- Optional ACPI helpers expose `xen_processor_present()` and `_PDC` capability sanitization.

Integration role:
- Administrative dom0-only interface for CPU hotplug state as seen by Xen, distinct from Linux logical CPU management.

Risks:
- Sysfs `online` is hidden for CPU0 because Xen never offlines BSP.
- State synchronization is asynchronous via VIRQ-triggered work; transient mismatches are possible.
- Error during full sync tears down all registered pcpu devices.

Study notes:
- The `struct device` embedding is straightforward; the notable part is that Xen CPU identity and Linux CPU identity are not assumed identical.
- Watch `sync_pcpu()` for create/update/remove behavior.

## `sources/bpf-next/drivers/xen/platform-pci.c`
Purpose: HVM Xen platform PCI driver used to bootstrap event-channel callback delivery and grant-table auto-translation frames through a synthetic Xen PCI device.

Important symbols/configuration:
- `platform_mmio` allocator carves MMIO space for grant-table frames.
- `get_callback_via()` encodes either ISA IRQ or PCI INTx callback info for `xen_set_callback_via()`.
- `platform_pci_probe()` enables the device, requests BARs, optionally installs IRQ callback handling, allocates grant-table MMIO space, sets up auto-translated grant frames, and calls `gnttab_init()`.
- `platform_pci_resume()` reprograms callback routing after resume when vector callbacks are not in use.

Dependencies:
- PCI core, Xen HVM callback APIs, event upcall handler `xen_evtchn_do_upcall`, grant-table bootstrap helpers.

Integration role:
- Early HVM bootstrap glue: without it, HVM guests lacking vector callbacks would not receive evtchn upcalls or have auto-translated grant-table frames configured.

Risks:
- Probe ordering matters: BAR/resource setup, IRQ callback programming, grant-table frame reservation, and `gnttab_init()` are chained.
- Uses a simple monotonic MMIO allocator over BAR1; overrun is fatal (`BUG_ON`).
- Error unwind must free IRQ and auto-xlat frames correctly.

Study notes:
- This is initialization plumbing, not a general runtime driver.
- Read together with `grant-table.c` for the HVM auto-translation path.

## `sources/bpf-next/drivers/xen/privcmd-buf.c`
Purpose: `/dev/xen/hypercall` mmap buffer backend that allocates shared anonymous pages for hypercall argument buffers and tracks them per file/VMA.

Important symbols/configuration:
- `struct privcmd_buf_private` owns a file-local list of active VMA allocations.
- `struct privcmd_buf_vma_private` holds refcount-like `users`, page count, and the allocated page array.
- `privcmd_buf_mmap()` allocates zeroed pages, maps them with `vm_map_pages_zero()`, and attaches VMA ops.
- `privcmd_buf_vma_fault()` always returns `SIGBUS`; mappings must already be backed.

Dependencies:
- Shared `privcmd.h` declarations, Linux miscdevice/file/VMA APIs.

Integration role:
- Supplies mmap-able hypercall buffers for the Xen privcmd stack without involving grant tables or foreign mappings.

Risks:
- Release path forcibly frees all file-owned VMAs still on the list; correctness depends on VMA open/close reference accounting.
- Only shared mappings are accepted.
- Any page allocation shortfall tears down the whole VMA allocation.

Study notes:
- This is a small self-contained allocator/tracker.
- The VMA list is file-scoped, not global, which keeps teardown simple.
