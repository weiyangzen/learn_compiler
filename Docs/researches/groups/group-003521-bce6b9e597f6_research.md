## `sources/bpf-next/drivers/xen/xen-pciback/pci_stub.c`
- Purpose: core Xen PCI stub/backend driver that “seizes” host PCI devices, keeps them detached from normal host drivers, and hands them to Xen pciback/frontends later via Xenbus.
- Important symbols/config: `PCISTUB_DRIVER_NAME`, module param `hide`, global lists `pcistub_device_ids`, `pcistub_devices`, deferred init via `seized_devices` and `initialize_devices`, AER/remove coordination via `pcistub_sem`, and sysfs driver attrs like `new_slot`, `remove_slot`, `quirks`, `permissive`, `allow_interrupt_control`.
- Key data structures: `pcistub_device_id` stores requested BDF matches; `pcistub_device` wraps `pci_dev` with `kref`, per-device spinlock, optional owning `xen_pcibk_device *pdev`, and optional ACPI GSI.
- Dependencies: Linux PCI core, Xen hypercalls (`PHYSDEVOP_prepare_msix`, `PHYSDEVOP_release_msix`), Xen ownership helpers, Xenbus for AER guest failure signalling, and pciback config-space helpers from `conf_space*`.
- Integration role: probe path matches hidden/overridden devices, allocates `xen_pcibk_dev_data`, snapshots PCI config, resets/disables devices, and exposes them to backend code; release paths restore saved state and clear Xen ownership; AER callbacks forward recovery phases to guest pcifront through shared memory/event channel.
- Concurrency model: global spinlocks guard device-id/device lists; per-device spinlock protects `pdev` attachment; `pcistub_sem` serializes AER with remove/reconfigure; krefs manage lifetime across backend/device handoff.
- Risks: lots of lock ordering and lifetime sensitivity around `pcistub_put_pci_dev`, AER wait/wakeup, and Xenbus-triggered removal; some cleanup paths assume `pci_get_drvdata()` exists; sysfs knobs like `permissive` and interrupt control deliberately weaken isolation/safety.
- Study notes: follow the main lifecycle `pcistub_probe -> pcistub_seize -> pcistub_init_device -> xen_pcibk_export_device -> pcistub_put_pci_dev/pcistub_remove`; AER flow centers on `common_process()` and flag handshakes in shared info.

## `sources/bpf-next/drivers/xen/xen-pciback/pciback.h`
- Purpose: shared ABI/header for Xen PCI backend pieces, defining backend device state, per-PCI bookkeeping, backend abstraction hooks, and exported helper APIs.
- Important symbols: `DRV_NAME`, flag bits `_PDEVF_op_active`, `_PCIB_op_pending`, `_EOI_pending`; `struct xen_pcibk_device`; `struct xen_pcibk_dev_data`; `struct xen_pcibk_backend`.
- Backend abstraction: `xen_pcibk_backend` lets xenbus choose between virtual PCI topology (`vpci`) and passthrough topology, with hooks for init/free/find/publish/release/add/get.
- Dependencies: Linux PCI/IRQ/workqueue APIs, Xen event channels, Xen PCI shared ring ABI from `xen/interface/io/pciif.h`, Xenbus device model.
- Integration role: inline helpers route frontend requests and device publishing through the selected backend implementation without exposing topology policy to callers.
- Risks: many callers assume `xen_pcibk_backend` and `pci_get_drvdata(dev)` are initialized; behavior differs materially by backend selection, so tracing calls across inline wrappers matters.
- Study notes: understand `xen_pcibk_device` as the per-xenbus-connection object and `xen_pcibk_dev_data` as the per-host-PCI-device object.

## `sources/bpf-next/drivers/xen/xen-pciback/pciback_ops.c`
- Purpose: handles active PCI operations requested by frontend guests over shared memory/event channels, including config-space access and MSI/MSI-X control.
- Important symbols: `xen_pcibk_control_isr`, `xen_pcibk_reset_device`, MSI/MSI-X helpers, `xen_pcibk_test_op_pending`, `xen_pcibk_do_one_op`, `xen_pcibk_handle_event`, `xen_pcibk_guest_interrupt`.
- Operation flow: event IRQ sets `_EOI_pending`, schedules `op_work` when `_XEN_PCIF_active` is set, copies `sh_info->op`, resolves guest-visible BDF to host `pci_dev`, executes command, writes result back, clears active flag, and notifies the frontend.
- Dependencies: shared info/ring flags from Xen PCI ABI, request IRQ/free IRQ, PCI MSI/MSI-X APIs, config-space helpers declared in `pciback.h`.
- Integration role: this is the runtime service path after xenbus attachment; `pci_stub.c` prepares/owns devices, backend topology maps BDFs, and this file performs guest-requested actions on them.
- Interrupt emulation: fake INTx handler support is controlled through `xen_pcibk_dev_data` flags; handler can stop ACKing when it detects an unshared IRQ line.
- Risks: correctness depends on bit/EOI memory ordering and exact flag transitions; MSI/MSI-X transitions interact with fake IRQ handler state; malformed or stale frontend state can produce device-not-found / partial cleanup scenarios.
- Study notes: trace `_XEN_PCIF_active`, `_PDEVF_op_active`, and `_EOI_pending` together; those bits define the backend request engine’s synchronization.

## `sources/bpf-next/drivers/xen/xen-pciback/vpci.c`
- Purpose: backend implementation that presents exported host PCI devices on a synthetic single-root virtual PCI bus to the guest.
- Important symbols: `struct vpci_dev_data`, per-virtual-slot `dev_list[32]`, `__xen_pcibk_add_pci_dev`, `__xen_pcibk_get_pci_dev`, `__xen_pcibk_get_pcifront_dev`, exported `xen_pcibk_vpci_backend`.
- Allocation policy: groups multifunction host devices onto the same virtual slot, except VFs at function 0 are isolated to avoid guest enumeration issues; non-bridge devices only.
- Dependencies: Linux list/mutex/PCI APIs plus generic pciback hooks from `pciback.h`.
- Integration role: used when xenbus selects the default `vpci` backend; it maps between guest-visible `(domain=0,bus=0,devfn)` and actual seized host devices for request routing and AER notifications.
- Risks: slot space is capped at 32; if no free slot exists export fails; mapping is list-based and linear; release paths rely on `pcistub_put_pci_dev()` for final reset/unassign.
- Study notes: compare `add`, `get`, and `find` methods together; they encode both guest-visible topology and reverse lookup for pcifront/AER.

## `sources/bpf-next/drivers/xen/xen-pciback/xenbus.c`
- Purpose: Xenbus-facing control plane for Xen PCI backend instances, handling backend allocation, frontend attachment, initial export, hot-add/hot-remove reconfiguration, and teardown.
- Important symbols/config: module param `passthrough`; `alloc_pdev`, `xen_pcibk_attach`, `xen_pcibk_export_device`, `xen_pcibk_reconfigure`, `xen_pcibk_frontend_changed`, `xen_pcibk_driver`, global `xen_pcibk_backend`.
- Backend selection: `xen_pcibk_xenbus_register()` picks `xen_pcibk_vpci_backend` by default or `xen_pcibk_passthrough_backend` if `passthrough=1`.
- Dependencies: Xenbus states/watch APIs, grant-ring mapping (`xenbus_map_ring_valloc`), interdomain evtchn binding, pcistub seize/release helpers, backend abstraction from `pciback.h`.
- Integration role: bridges Xenstore configuration (`num_devs`, `dev-N`, `state-N`, ring refs, evtchn, magic`) to actual host PCI ownership and per-connection runtime state.
- State machine: backend starts in `InitWait`, exports configured devices, publishes roots/vdevs, attaches shared ring/event channel when frontend reaches `Initialised`, then handles reconfigure/closing/closed transitions.
- Risks: many failure paths call `xenbus_dev_fatal`, so Xenstore state can drive teardown quickly; attach/disconnect and reconfigure both take `dev_lock`, and hot-remove relies on correct guest-visible BDF lookup.
- Study notes: this is the orchestration layer; pair it with `pci_stub.c` for physical device ownership and `pciback_ops.c` for post-attachment request serving.

## `sources/bpf-next/drivers/xen/xen-scsiback.c`
- Purpose: Xen paravirtual SCSI backend driver that exposes target-core-backed LUNs to Xen guests over the vscsi Xenbus/grant/event-channel protocol.
- Important symbols/config: module params `log_print_stat`, `max_buffer_pages`; core structs `vscsibk_info`, `vscsibk_pend`, `v2p_entry`, `scsiback_tport`, `scsiback_tpg`, `scsiback_nexus`; fabric ops table `scsiback_ops`; xenbus driver `scsiback_driver`.
- Request path: frontend ring requests are translated from virtual `(channel,target,lun)` to target-core portal group/LUN, guest grant pages are mapped into scatterlists, then `target_submit*` APIs execute CDBs or TMRs; completion sends Xen ring responses with translated result/sense data.
- Dependencies: Xenbus backend APIs, grant-table mapping, late-EOI IRQ handling, Xen vscsi ABI, Linux SCSI scatterlists, and LIO/target-core fabric APIs/configfs.
- Integration role: combines two subsystems: Xen transport on the frontend-facing side and target-core fabric registration/configfs on the backend-facing side. Xenstore hotplug updates the virtual-to-physical translation table.
- Memory/resource model: per-request tags come from target session tag pool; mapped grant pages are cached in `gnttab_page_cache`; outstanding replies are reference-counted via `nr_unreplied_reqs`.
- Risks: very stateful and lock-heavy; grant mapping/unmapping must stay balanced; translation entries keep target portal groups alive via krefs/counters; bad frontend segment metadata can trigger early failures; teardown waits for unreplied requests.
- Study notes: separate it into three layers when reading: Xen transport/ring handling, grant/scatterlist marshalling, and target-core/configfs fabric logic.

## `sources/bpf-next/drivers/xen/xenbus/Makefile`
- Purpose: build composition for Xenbus support objects.
- Important configuration: always builds `xenbus.o` from `xenbus_client.o`, `xenbus_comms.o`, `xenbus_xs.o`, `xenbus_probe.o`; conditionally adds `xenbus_probe_backend.o` with `CONFIG_XEN_BACKEND`; builds `xenbus_dev_frontend.o` always, `xenbus_dev_backend.o` for backend support, and `xenbus_probe_frontend.o` for frontend bus support.
- Dependencies: Kbuild config symbols `CONFIG_XEN_BACKEND` and `CONFIG_XEN_XENBUS_FRONTEND`.
- Integration role: shows that client/comms/probe pieces are core Xenbus plumbing, while backend/frontend probe/device interfaces are feature-gated.
- Risks: feature availability is split across multiple config symbols; code analysis should not assume backend/frontend probe objects are always linked.
- Study notes: useful as the map of which files are foundational versus optional bus roles.

## `sources/bpf-next/drivers/xen/xenbus/xenbus.h`
- Purpose: private internal header for Xenbus implementation, exposing bus-type internals, request/reply tracking, watch events, and internal subsystem entry points.
- Important symbols: `struct xen_bus_type`, `enum xenstore_init`, `struct xs_watch_event`, `enum xb_req_state`, `struct xb_req_data`, globals like `xen_store_domain_type`, `xs_response_mutex`, `xs_reply_list`, `xb_write_list`, `xb_waitq`, `xb_write_mutex`, `xb_dev_generation_id`.
- Dependencies: Linux mutex/uio/list/waitqueue/kref, public Xenbus interfaces from `<xen/xenbus.h>`.
- Integration role: shared contract across `xenbus_client.c`, `xenbus_comms.c`, and probe files; notably it separates transport request state (`xb_req_data`) from device enumeration/bus logic (`xen_bus_type`).
- Risks: many internal APIs assume exact locking/queue semantics across files; this header exposes mutable globals that are central to xenstore transport correctness.
- Study notes: read this before the Xenbus `.c` files to decode terminology like “otherend”, request states, and bus roots/levels.

## `sources/bpf-next/drivers/xen/xenbus/xenbus_client.c`
- Purpose: client-facing Xenbus utility layer for drivers, covering watch registration, device state transitions, event-channel/ring setup helpers, and ring mapping/unmapping for shared-memory protocols.
- Important symbols: `xenbus_watch_path*`, `xenbus_switch_state`, `xenbus_dev_error/fatal`, `xenbus_setup_ring`, `xenbus_teardown_ring`, `xenbus_alloc_evtchn`, `xenbus_map_ring_valloc`, `xenbus_unmap_ring_vfree`, `xenbus_read_driver_state`, ring-op backends `ring_ops_pv`/`ring_ops_hvm`.
- Dependencies: Xen grant table, balloon/unpopulated page allocation, event channels, HVM/PV differences, Xenbus public device model.
- Integration role: shared service library for frontend/backend protocol drivers such as pciback and scsiback; it abstracts grant-ring import/export and standardized Xenbus error/state handling.
- PV vs HVM split: PV mapping uses `get_vm_area` and `GNTMAP_contains_pte`; HVM mapping uses ballooned pages plus `vmap`; `xenbus_ring_ops_init()` selects implementation at boot.
- Risks: grant-map failures can leak VM areas/pages if unmap fails; `__xenbus_switch_state` deliberately treats some state mismatches as vanished peers; ring mapping limits are capped by `XENBUS_MAX_RING_GRANTS`.
- Study notes: for data-plane drivers, the most relevant helpers are ring map/unmap and event channel allocation; for control-plane drivers, state switching and fatal error reporting are central.

## `sources/bpf-next/drivers/xen/xenbus/xenbus_comms.c`
- Purpose: low-level Xenstore transport engine using the shared xenstore ring plus event channel, with a kernel thread handling request writes and response/watch message reads.
- Important symbols: global queues `xs_reply_list`, `xb_write_list`, waitqueue `xb_waitq`, thread `xenbus_thread`, IRQ handler `wake_waiting`, ring I/O helpers `xb_write`/`xb_read`, stateful parsers `process_msg` and `process_writes`, `xb_init_comms`.
- Dependencies: xenstore shared interface (`xen_store_interface`), event channel IRQ binding, Xenbus internal request objects `xb_req_data`, kernel thread/workqueue primitives.
- Integration role: sits beneath all Xenbus requests. Higher layers enqueue `xb_req_data`; this file serializes them onto the xenstore ring and matches responses back by request ID.
- Concurrency model: read/write sides share global queues guarded by `xb_write_mutex`; `xs_response_mutex` blocks save/restore while a message is partially read; the thread wakes on ring IRQs or pending writes.
- Risks: `process_msg` and `process_writes` maintain static incremental state across wakeups, so partial-message handling is subtle; corrupted ring indexes reset producer/consumer indexes and can break communication; only one outstanding reply is expected in practice.
- Study notes: this is transport machinery, not device enumeration. Follow request state changes `queued -> wait_reply -> got_reply/aborted`.

## `sources/bpf-next/drivers/xen/xenbus/xenbus_dev_backend.c`
- Purpose: misc-device interface for privileged userspace/backend tooling to bootstrap a xenstore connection for backend use.
- Important symbols: `xenbus_backend_open`, `xenbus_alloc`, `xenbus_backend_ioctl`, `xenbus_backend_mmap`, miscdevice `"xen/xenbus_backend"`.
- IOCTL ABI: `IOCTL_XENBUS_BACKEND_EVTCHN` returns current xenstore evtchn; `IOCTL_XENBUS_BACKEND_SETUP` allocates an unbound evtchn for the specified domain and publishes grant access using reserved xenstore grant ref.
- Dependencies: CAP_SYS_ADMIN checks, xenstore suspend/resume helpers, grant-table reserved xenstore grant, event-channel hypercall ops, miscdevice framework.
- Integration role: provides the user-kernel ABI for starting xenstored/backend-side communication in scenarios where dom0/backend tooling needs explicit setup.
- Risks: setup is intentionally one-shot when `xenstored_ready` is already true; code suspends xenstore comms during reconfiguration, so failure handling matters; the mmap path exposes xenstore shared page directly to privileged userspace.
- Study notes: short file but ABI-relevant because it defines how backend userspace obtains the shared xenstore page and evtchn.

## `sources/bpf-next/drivers/xen/xenbus/xenbus_dev_frontend.c`
- Purpose: userspace-accessible `/dev/xen/xenbus`-style frontend interface that proxies raw xenstore messages, transactions, and watches through the kernel Xenbus transport.
- Important symbols: `struct xenbus_file_priv`, transaction tracking via `xenbus_transaction_holder`, queued read replies via `read_buffer`, watch adapters, `xenbus_file_read/write/poll/open/release`, `xenbus_dev_queue_reply`, exported `xen_xenbus_fops`.
- Message handling: writes may arrive partially, are buffered until a full `xsd_sockmsg + payload` is available, then either register/unregister watches or submit a xenstore request; replies and watch events are queued for later reads.
- Dependencies: Xenbus transport internals (`xenbus_dev_request_and_reply`, `xs_request_exit`, watch registration), miscdevice/file-ops infrastructure, user-copy APIs.
- Integration role: userspace control surface over the same Xenstore connection used by kernel Xenbus code, with per-open-file tracking of transactions and watches.
- Concurrency/lifetime: `msgbuffer_mutex` serializes request assembly and transaction/watch lists; `reply_mutex` protects queued replies; file-private cleanup is deferred to workqueue context to avoid deadlock if invoked from xenbus thread.
- Risks: malformed userspace messages are easy to produce; partial writes intentionally accumulate state; transaction generation IDs interact with xenstore restart/resume handling and may synthesize `EAGAIN`/`OK`.
- Study notes: useful for ABI review because it mirrors raw xenstore protocol framing, not higher-level device semantics.

## `sources/bpf-next/drivers/xen/xenbus/xenbus_probe.c`
- Purpose: core Xenbus device-model implementation for matching, probing, removing, restoring, and enumerating Xen devices from Xenstore.
- Important symbols: exported globals `xen_store_evtchn`, `xen_store_interface`, `xen_store_domain_type`; device helpers `xenbus_match`, `xenbus_dev_probe/remove`, `xenbus_probe_node/devices`, `xenbus_dev_changed`, power hooks `xenbus_dev_freeze/restore/thaw`, xenstore notifier chain, initialization logic `xenbus_init`, `xenbus_probe_initcall`.
- Dependencies: Xen HVM/PV detection and params, Xenstore shared page/event channel setup, bus/device core, watch registration, proc/xen compatibility, notifier and initcall infrastructure.
- Integration role: this is the main Xenbus bootstrap and enumeration layer. It discovers whether xenstore is PV/HVM/local, maps the interface, starts comms, then later enumerates frontend/backend buses and reacts to Xenstore path changes.
- Device lifecycle: creates `struct xenbus_device` from store paths, probes via bus-specific drivers, tracks `otherend`, creates sysfs attributes, and force-cleans devices if Xenstore nodes vanish or backend identity resets.
- Risks: initialization is highly environment-dependent (`XS_PV`, `XS_HVM`, `XS_LOCAL`); delayed HVM callback/xenstore readiness is tricky; `dev->vanished` handling exists to recover from backend crashes/reset but makes state transitions nontrivial.
- Study notes: this file explains overall Xenbus startup order and is the anchor for understanding the frontend/backend probe files.

## `sources/bpf-next/drivers/xen/xenbus/xenbus_probe_backend.c`
- Purpose: backend-half Xenbus bus definition and enumeration logic for paths under `backend/...`.
- Important symbols: `backend_bus_id`, `xenbus_backend` bus descriptor, `be_watch`, `read_frontend_details`, `__xenbus_register_backend`, notifier callback `backend_probe_and_watch`, shrinker callback `backend_shrink_memory_count`.
- Dependencies: Xenbus core helpers from `xenbus_probe.c`, backend Xenstore layout, notifier registration when xenstore becomes ready, optional driver reclaim hook.
- Integration role: defines the `"xen-backend"` bus, generates modaliases `xen-backend:<type>`, enumerates backend instances, and watches the `backend` Xenstore subtree for hotplug/removal.
- Extra behavior: exposes `xenbus_dev_is_online()` helper and installs a shrinker that opportunistically invokes per-driver `reclaim_memory` callbacks under memory pressure.
- Risks: backend bus IDs depend on readable `frontend-id` and `frontend` nodes; watch callbacks assume xenstore tree layout; shrinker path uses `down_trylock` and may skip reclaim if devices are busy.
- Study notes: small but important glue for all backend drivers such as pciback and scsiback.

## `sources/bpf-next/drivers/xen/xenbus/xenbus_probe_frontend.c`
- Purpose: frontend-half Xenbus bus definition and enumeration logic for paths under `device/...`, plus boot-time waiting and reconnect/reset behavior.
- Important symbols: `frontend_bus_id`, `xenbus_frontend` bus descriptor, `fe_watch`, `__xenbus_register_frontend`, wait helpers `wait_for_devices`, reset helpers `xenbus_reset_state/front_end`.
- Dependencies: Xenbus core, Xen platform PCI/callback environment, PM hooks, Xenstore notifier registration.
- Integration role: defines the `"xen"` bus, probes frontend PV devices, watches `device` subtree, and optionally waits during boot until essential/non-essential frontend devices finish connecting.
- Special handling: ignores `console/0`, supports delayed restore when xenstored is local, and on HVM can force frontend/backend state resets for reconnect after kexec/kdump-like situations.
- Risks: boot wait logic can stall for up to 5 minutes total; readiness depends on driver `is_ready` and `not_essential` callbacks; reset code writes Xenstore state transitions directly and relies on backend cooperation.
- Study notes: if analyzing guest boot behavior or device reconnect semantics, this is the key frontend orchestration file.
