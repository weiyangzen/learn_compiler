## `sources/bpf-next/drivers/scsi/fcoe/fcoe.c`
- Purpose: main software FCoE transport driver. It binds an `fc_lport`/`Scsi_Host` to a Linux `net_device`, manages RX/TX encapsulation, FIP/FCoE packet hooks, DDP hooks, vport lifecycle, and module init/exit.
- Important symbols/configuration: module params `ddp_min`, `debug_logging`, `e_d_tov`, `r_a_tov`; global `fcoe_config_mutex`, `fcoe_wq`, `fcoe_hostlist`, per-CPU `fcoe_percpu`; templates `fcoe_sysfs_templ`, `fcoe_libfc_fcn_templ`, `fcoe_nport_fc_functions`, `fcoe_vport_fc_functions`, `fcoe_shost_template`; transport registration via `fcoe_sw_transport`.
- Dependencies/integration: heavy coupling to `libfc`, `libfcoe`, FC transport, SCSI midlayer, netdevice notifier/DCB notifier, VLAN helpers, and netdev offload callbacks such as `ndo_fcoe_enable`, `ndo_fcoe_ddp_*`, `ndo_fcoe_get_hbainfo`, `ndo_fcoe_get_wwn`. `fcoe_if_create()` is the central constructor path tying interface creation, lport config, shost config, libfc config, and exchange-manager setup together.
- Data path notes: `fcoe_rcv()` validates and CPU-shards incoming FCoE frames into per-CPU work queues; `fcoe_recv_frame()` linearizes, strips headers/trailers, validates CRC/version, then hands frames to `fc_exch_recv()`. `fcoe_xmit()` builds Ethernet/FCoE headers, applies CRC offload or software CRC, supports VLAN hw tagging and FCoE LSO, then sends through `fcoe_port_send()`.
- Risks/study notes: locking is spread across RTNL, `fcoe_config_mutex`, per-lport mutexes, per-CPU queue locks, and workqueue context, so teardown races are a primary study area. Visible sharp edges include `fcoe_hostlist_lookup()` dereferencing `fcoe` before null-checking it, `fcoe_fdmi_info()` leaking `fdmi` on `ndo_fcoe_get_hbainfo()` failure, and `fcoe_recv_frame()` ignoring the return value of `skb_linearize()`. Also note the driver explicitly rejects bond masters and supports shared offload exchange managers across VLANs on the same real device.

## `sources/bpf-next/drivers/scsi/fcoe/fcoe.h`
- Purpose: local header for the software FCoE driver, defining driver constants, logging helpers, and the `struct fcoe_interface` wrapper that pairs netdevice-facing state with an embedded `struct fcoe_ctlr`.
- Important symbols/configuration: queue depth constants, WWN/command/XID limits, version/name/vendor strings, debug bitmasks `FCOE_LOGGING` and `FCOE_NETDEV_LOGGING`, and pointer-arithmetic helpers `fcoe_to_ctlr()` / `fcoe_from_ctlr()`.
- Dependencies/integration: relies on `struct fcoe_ctlr` and `struct fcoe_port` layout from libfcoe/libfc-visible structures; `fcoe_netdev()` is the main inline bridge from an `fc_lport` back to the owning `net_device`.
- Risks/study notes: `fcoe_to_ctlr()` / `fcoe_from_ctlr()` assume `struct fcoe_ctlr` and `struct fcoe_interface` are allocated contiguously in a very specific order, so any allocation/layout change would break core object recovery. Logging macros are side-effect-capable wrappers and should be read as conditional execution, not pure formatting helpers.

## `sources/bpf-next/drivers/scsi/fcoe/fcoe_ctlr.c`
- Purpose: libfcoe controller implementation. It owns the FIP state machine, FCF discovery/selection, FIP encapsulation/decapsulation, keep-alives, VLAN discovery, pre-FIP fallback, and VN2VN discovery/login behavior.
- Important symbols/configuration: FIP state strings in `fcoe_ctlr_states[]`; lifecycle entry points `fcoe_ctlr_init()`, `fcoe_ctlr_destroy()`, `fcoe_ctlr_link_up()`, `fcoe_ctlr_link_down()`; packet builders/parsers such as `fcoe_ctlr_solicit()`, `fcoe_ctlr_encaps()`, `fcoe_ctlr_recv_adv()`, `fcoe_ctlr_recv_els()`; VN2VN-specific logic under `fcoe_ctlr_vn_*`; libfc bridge `fcoe_libfc_config()`.
- Dependencies/integration: sits between the low-level FCoE netdev driver and libfc. It calls driver-provided hooks `send`, `update_mac`, `get_src_addr`, uses libfc discovery/rport/exchange/login APIs, and optionally mirrors FCF state into sysfs through `fcoe_ctlr_device` / `fcoe_fcf_device`.
- Control-flow notes: classic fabric mode discovers FCFs from advertisements, delays selection, stores a pending FLOGI skb for later encapsulated send/retry, and sends controller/port keep-alives on timers. VN2VN mode switches libfc discovery callbacks, negotiates a port ID via probe/claim/beacon exchange, then populates remote ports directly.
- Risks/study notes: this file is concurrency-heavy, mixing `ctlr_mutex`, `ctlr_lock`, discovery mutexes, timers, RCU list walks, and workqueues. Packet parsers are strict about descriptor ordering and duplicates; subtle interoperability issues will likely live there. `fcoe_ctlr_mode_set()` changes libfc discovery wiring based on mode and assumes the lport is reset/disabled. FLOGI retry logic and `sel_fcf` replacement are worth tracing carefully because they drive fallback behavior across fabrics.

## `sources/bpf-next/drivers/scsi/fcoe/fcoe_sysfs.c`
- Purpose: sysfs and bus-layer plumbing for FCoE controllers (`fcoe_ctlr_device`) and discovered FCFs (`fcoe_fcf_device`), including attributes, controller/FCF object lifetime, and delayed dev-loss handling.
- Important symbols/configuration: module param `fcf_dev_loss_tmo`; generated device attributes for controller mode/enabled/FIP VLAN responder/LESB/timers and FCF identity/state/priority/VLAN; `fcoe_bus_type`; object constructors/destructors `fcoe_ctlr_device_add()`, `fcoe_ctlr_device_delete()`, `fcoe_fcf_device_add()`, `fcoe_fcf_device_delete()`.
- Dependencies/integration: used by the FCoE transport and controller layers to expose runtime objects to sysfs. It depends on callback template members in `struct fcoe_sysfs_function_template` for driver-specific reads/writes and on bus-wide store handlers `fcoe_ctlr_create_store()` / `fcoe_ctlr_destroy_store()` from `fcoe_transport.c`.
- Lifecycle notes: controller objects own ordered workqueues for immediate work and delayed devloss work. FCF deletion is two-phase: mark disconnected and queue delayed removal, then unregister the device in `fcoe_fcf_device_final_delete()`.
- Risks/study notes: `store_ctlr_enabled()` mutates `ctlr->enabled` before calling the driver callback, so callback failure leaves the visible state changed. Attr-generation macros compress a lot of behavior; when studying a sysfs field, check whether it uses a callback-backed getter or direct private state. Object lifetime is device-model-driven, so workqueue flush order and `device_unregister()` timing matter.

## `sources/bpf-next/drivers/scsi/fcoe/fcoe_transport.c`
- Purpose: shared libfcoe transport registry and userspace control surface. It tracks available FCoE transports, maps netdevices to chosen transports, implements module-param create/destroy/enable/disable/show commands, and provides shared helpers like LESB and speed conversion.
- Important symbols/configuration: global registries `fcoe_transports` and `fcoe_netdevs` guarded by `ft_mutex` / `fn_mutex`; module params `debug_logging`, `show`, `create`, `create_vn2vn`, `destroy`, `enable`, `disable`; helpers `fcoe_transport_attach()/detach()`, `fcoe_link_speed_update()`, `fcoe_get_lesb()`, `fcoe_validate_vport_create()`, `fcoe_fc_crc()`, queue/backlog helpers.
- Dependencies/integration: this is the glue between higher-level sysfs/module-param control and transport implementations such as `fcoe_sw_transport` in `fcoe.c`. It also depends on netdevice notifiers to clean up mappings when interfaces disappear.
- Data-path notes: TX helper side provides `fcoe_start_io()`, pending-queue draining, timer retry, and paged CRC/EOF fragment allocation. Control-path side resolves interface names to `net_device`, chooses the first transport whose `.match()` accepts the device, then delegates lifecycle calls.
- Risks/study notes: the mapping layer is independent from actual transport lifetime, so consistency between `fcoe_add_netdev_mapping()` and transport create/destroy callbacks is a key area. `fcoe_link_speed_update()` only checks a subset of ethtool-supported modes explicitly visible here. `fcoe_start_io()` clones before transmit rather than consuming the original skb directly, which matters for ownership reasoning.

## `sources/bpf-next/drivers/scsi/fcoe/libfcoe.h`
- Purpose: local debug/logging header for libfcoe-side code.
- Important symbols/configuration: exported `libfcoe_debug_logging`; bitmasks `LIBFCOE_LOGGING`, `LIBFCOE_FIP_LOGGING`, `LIBFCOE_TRANSPORT_LOGGING`, `LIBFCOE_SYSFS_LOGGING`; logging macros `LIBFCOE_DBG`, `LIBFCOE_FIP_DBG`, `LIBFCOE_TRANSPORT_DBG`, `LIBFCOE_SYSFS_DBG`.
- Dependencies/integration: included by controller, transport, and sysfs sources to keep their logging categories aligned under one module parameter.
- Risks/study notes: macros reference live objects (`fip->lp->host->host_no`, `cdev->id`), so they assume those objects remain valid at log time. Debug output is intentionally cheap when disabled via the outer bitmask guard.

## `sources/bpf-next/drivers/scsi/fdomain.c`
- Purpose: core PIO SCSI host implementation for Future Domain TMC-16x0/TMC-3260-family adapters. It handles chip identification, register-level command sequencing, interrupt/workqueue processing, data FIFO transfers, abort/reset, and BIOS geometry.
- Important symbols/configuration: `enum chip_type`, `struct fdomain`, `FIFO_COUNT`, `PARITY_MASK`; hardware helpers `fdomain_make_bus_idle()`, `fdomain_identify()`, `fdomain_reset()`, `fdomain_select()`; asynchronous core `fdomain_irq()` plus `fdomain_work()`; host constructor/destructor `fdomain_create()` / `fdomain_destroy()`.
- Dependencies/integration: used by both ISA and PCI front-ends via `fdomain_create()`. It depends on register definitions in `fdomain.h`, SCSI midlayer helpers (`scsi_done`, `scsi_add_host`, sg kmap helpers), and the legacy `struct scsi_pointer` private command state machine.
- Execution model: only one outstanding command (`can_queue = 1`, `fd->cur_cmd`) is tracked. IRQ handler only acknowledges and schedules `fdomain_work()`, where the actual SCSI phase machine advances through arbitration, selection, command, data, status, and message phases.
- Risks/study notes: this is timing-sensitive legacy code with busy waits (`mdelay`), PIO FIFO reads/writes, and chip-specific behavior branches. Throughput and latency are bounded by single-command serialization and workqueue completion. The use of `struct scsi_pointer` phase flags is central; understanding those flags is necessary before modifying the transfer path.

## `sources/bpf-next/drivers/scsi/fdomain.h`
- Purpose: shared register/bitfield definitions and public prototypes for the Future Domain core plus ISA/PCI wrappers.
- Important symbols/configuration: I/O region sizes, BIOS size, phase flag enum (`in_arbitration`, `in_selection`, `disconnect`, `aborted`, etc.), complete register map from `REG_SCSI_DATA` through `REG_FIFO_COUNT`, chip capability comments, PM macro `FDOMAIN_PM_OPS`, and exported constructors `fdomain_create()` / `fdomain_destroy()`.
- Dependencies/integration: the header is the ABI between `fdomain.c` and the bus-specific front-ends. Register constants are also the main hardware documentation embedded in code.
- Risks/study notes: many registers are overloaded read/write ports with chip-generation caveats documented only in comments, so any behavioral study should keep chip-type checks and comment markers `(@)` / `(#)` in sync with the data sheet assumptions.

## `sources/bpf-next/drivers/scsi/fdomain_isa.c`
- Purpose: ISA front-end and probe logic for Future Domain adapters. It supports BIOS-signature discovery, fixed-port probing, and explicit module-parameter configuration for up to four boards.
- Important symbols/configuration: module params `io[]`, `irq[]`, `scsi_id[]`; BIOS address table `addresses[]`, port list `ports[]`, IRQ decode table `irqs[]`, BIOS signature table `signatures[]`; probe hooks `fdomain_isa_match()` and `fdomain_isa_param_match()`.
- Dependencies/integration: acquires ISA I/O regions, optionally ioremaps BIOS ROM space to identify cards and derive base addresses, then delegates actual host creation to `fdomain_create()`. Registered through `struct isa_driver fdomain_isa_driver`.
- Probe notes: the default path first scans known BIOS addresses, then known I/O ports. If a BIOS signature is found without an embedded I/O base, `saved_sig` persists the discovered BIOS profile for later port probing so the adapter’s default SCSI ID can still be inferred.
- Risks/study notes: discovery depends on hard-coded ROM signatures and legacy jumper/register decoding. `saved_sig` is global probe state, so multi-board or unusual probe ordering deserves caution. Error handling is straightforward region-based cleanup, but this code assumes the core driver is the authoritative hardware validator.

## `sources/bpf-next/drivers/scsi/fdomain_pci.c`
- Purpose: PCI front-end for the Future Domain 36C70/TMC-3260 path.
- Important symbols/configuration: `fdomain_pci_probe()`, `fdomain_pci_remove()`, PCI ID table with `PCI_VENDOR_ID_FD` / `PCI_DEVICE_ID_FD_36C70`, and `module_pci_driver(fdomain_pci_driver)`.
- Dependencies/integration: performs standard PCI enable/request-regions flow, uses BAR0 start/length and `pdev->irq`, then calls `fdomain_create()` with fixed SCSI ID 7. Removal mirrors that by calling `fdomain_destroy()`, releasing regions, and disabling the device.
- Risks/study notes: only BAR0 is used, and the driver explicitly rejects zero-length BAR0. There is no extra PCI-specific DMA/resource setup because the shared core is PIO-oriented.

## `sources/bpf-next/drivers/scsi/fnic/Makefile`
- Purpose: Kbuild aggregation for the FNIC driver object when `CONFIG_FCOE_FNIC` is enabled.
- Important symbols/configuration: `obj-$(CONFIG_FCOE_FNIC) += fnic.o`; composite object list `fnic-y := ...` including transport/control/data-path pieces (`fip.o`, `fnic_main.o`, `fnic_scsi.o`) and Cisco vNIC support files (`vnic_cq.o`, `vnic_dev.o`, `vnic_rq.o`, `vnic_wq*.o`).
- Dependencies/integration: defines the internal build composition only; it shows that FNIC is split across both FCoE/FIP logic and generic Cisco VIC queue/device helpers.
- Risks/study notes: for build- or link-related research, this file is the authoritative manifest for the FNIC object graph visible in this prompt.

## `sources/bpf-next/drivers/scsi/fnic/cq_desc.h`
- Purpose: hardware descriptor ABI for FNIC/Cisco completion queues.
- Important symbols/configuration: `enum cq_desc_types`; 16-byte `struct cq_desc` with `completed_index`, `q_number`, `type_specfic[11]`, `type_color`; bit masks/shifts for type/color/queue/index fields; inline decoder `cq_desc_dec()`.
- Dependencies/integration: intended for queue-processing code elsewhere in FNIC/vNIC sources. Uses little-endian fields and Linux memory barriers.
- Risks/study notes: layout and bitfield masks are hardware-contract sensitive. `cq_desc_dec()` deliberately reads the color bit first and issues `rmb()` before reading the rest, reflecting a producer-consumer rule that hardware writes color last; any fast-path consumer must preserve that ordering discipline.
