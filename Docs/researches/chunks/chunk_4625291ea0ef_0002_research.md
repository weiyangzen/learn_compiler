# Chunk Research: chunk_4625291ea0ef_0002

Source path: `sources/linux/drivers/scsi/mpt3sas/mpt3sas_scsih.c`
Line range: 8938-14182

## Scope

This chunk is the final 5,245-line slice of `mpt3sas_scsih.c`. It starts in the tail of `_scsih_sas_device_status_change_event_debug()` at the formatted status print, then covers SAS/PCIe/IR firmware-event handling, post-reset device reconciliation, shutdown/remove/power-management paths, PCI error recovery, PCI device matching, SCSI host templates, driver probe, and module init/exit.

The chunk is not standalone C because line 8938 is inside a function opened before the range. From line 8953 onward, all visible function and table definitions are complete through `module_exit(_mpt3sas_exit)`.

## APIs And Data Defined

Visible exported or cross-file functions:

- `mpt3sas_scsih_pre_reset_handler(struct MPT3SAS_ADAPTER *ioc)` logs the pre-reset callback.
- `mpt3sas_scsih_clear_outstanding_scsi_tm_commands(struct MPT3SAS_ADAPTER *ioc)` marks pending internal SCSI/TM commands as reset, frees their SMIDs, completes waiters, clears pending add/remove bitmaps, cleans firmware events, and flushes running commands.
- `mpt3sas_scsih_reset_done_handler(struct MPT3SAS_ADAPTER *ioc)` refreshes port/vphy state, prepares all devices as deleted, rebuilds enclosure state, marks responding SAS/PCIe/RAID/expander objects, and schedules error-recovery deletion logic after reset.
- `mpt3sas_scsih_event_callback(struct MPT3SAS_ADAPTER *ioc, u8 msix_index, u32 reply)` is the interrupt-time firmware event callback. It validates the event reply, does quick in-ISR filtering/preprocessing, allocates `fw_event_work`, copies event payload data, and queues work for user-context processing.

Static firmware-event and device-management helpers:

- SAS status/debug and reset-busy handling: `_scsih_sas_device_status_change_event_debug()`, `_scsih_sas_device_status_change_event()`.
- PCIe/NVMe discovery and topology: `_scsih_check_pcie_access_status()`, `_scsih_pcie_device_remove_from_sml()`, `_scsih_pcie_check_device()`, `_scsih_pcie_add_device()`, `_scsih_pcie_topology_change_event_debug()`, `_scsih_pcie_topology_change_event()`, `_scsih_pcie_device_status_change_event_debug()`, `_scsih_pcie_device_status_change_event()`, `_scsih_pcie_enumeration_event()`.
- Enclosure and SAS broadcast/discovery events: `_scsih_sas_enclosure_dev_status_change_event_debug()`, `_scsih_sas_enclosure_dev_status_change_event()`, `_scsih_sas_broadcast_primitive_event()`, `_scsih_sas_discovery_event()`, `_scsih_sas_device_discovery_error_event()`.
- Integrated RAID helpers/events: `_scsih_ir_fastpath()`, `_scsih_reprobe_lun()`, `_scsih_sas_volume_add()`, `_scsih_sas_volume_delete()`, `_scsih_sas_pd_expose()`, `_scsih_sas_pd_hide()`, `_scsih_sas_pd_delete()`, `_scsih_sas_pd_add()`, `_scsih_sas_ir_config_change_event_debug()`, `_scsih_sas_ir_config_change_event()`, `_scsih_sas_ir_volume_event()`, `_scsih_sas_ir_physical_disk_event()`, `_scsih_sas_ir_operation_status_event_debug()`, `_scsih_sas_ir_operation_status_event()`.
- Reset reconciliation and rescan: `_scsih_prep_device_scan()`, `_scsih_update_device_qdepth()`, `_scsih_mark_responding_sas_device()`, `_scsih_create_enclosure_list_after_reset()`, `_scsih_search_responding_sas_devices()`, `_scsih_mark_responding_pcie_device()`, `_scsih_search_responding_pcie_devices()`, `_scsih_mark_responding_raid_device()`, `_scsih_search_responding_raid_devices()`, `_scsih_mark_responding_expander()`, `_scsih_search_responding_expanders()`, `_scsih_remove_unresponding_devices()`, `_scsih_refresh_expander_links()`, `_scsih_scan_for_devices_after_reset()`.
- Firmware workqueue plumbing: `_mpt3sas_fw_work()`, `_firmware_event_work()`, `_firmware_event_work_delayed()`.
- Removal, shutdown, and probe helpers: `_scsih_expander_node_remove()`, `_scsih_nvme_shutdown()`, `_scsih_ir_shutdown()`, `_scsih_get_shost_and_ioc()`, `scsih_remove()`, `scsih_shutdown()`, `_scsih_probe_boot_devices()`, `_scsih_probe_raid()`, `get_next_sas_device()`, `sas_device_make_active()`, `_scsih_probe_sas()`, `get_next_pcie_device()`, `pcie_device_make_active()`, `_scsih_probe_pcie()`, `_scsih_probe_devices()`.
- SCSI scan and queue callbacks: `scsih_scan_start()`, `_scsih_complete_devices_scanning()`, `scsih_scan_finished()`, `scsih_map_queues()`.
- PCI/PM and driver lifecycle: `_scsih_determine_hba_mpi_version()`, `_scsih_probe()`, `scsih_suspend()`, `scsih_resume()`, `scsih_pci_error_detected()`, `scsih_pci_slot_reset()`, `scsih_pci_resume()`, `scsih_pci_mmio_enabled()`, `scsih_init()`, `scsih_exit()`, `_mpt3sas_init()`, `_mpt3sas_exit()`.

Static data and registration structures:

- `mpt2sas_driver_template` and `mpt3sas_driver_template` are the `scsi_host_template` instances for SAS 2.0 and SAS 3.x generation HBAs. Both bind queueing, target/device allocation, scan, queue-depth, error-handler, and BIOS callbacks; the mpt3 template additionally provides blk-mq queue mapping and polling callbacks.
- `mpt2sas_raid_functions` and `mpt3sas_raid_functions` define RAID transport callbacks for state/resync reporting.
- `mpt3sas_pci_table` lists supported Broadcom/LSI/ATTO PCI IDs and exports them through `MODULE_DEVICE_TABLE`.
- `_mpt3sas_err_handler` wires PCI error recovery callbacks.
- `scsih_pm_ops` wires suspend/resume callbacks.
- `mpt3sas_driver` wires the PCI driver name, ID table, probe/remove/shutdown, error handlers, and PM ops.
- `module_init(_mpt3sas_init)` and `module_exit(_mpt3sas_exit)` register the module lifecycle entry points.

## Control Flow

Firmware event flow starts in interrupt context at `mpt3sas_scsih_event_callback()`. It returns early for PCI error recovery, invalid reply pointers, ignored/default event classes, non-AEN broadcast primitives, busy broadcast AENs, and topology events during host reset. For events it handles, it may run quick prechecks such as topology delete/remove detection, IR unhide/delete checks, SAS device reset-busy updates, temperature warnings, active-cable notices, or WarpDrive log decoding. It then allocates a `fw_event_work`, optionally allocates a per-entry retry array for SAS or PCIe topology events, copies event data, sets metadata, queues it, drops its reference, and returns `1` so the base interrupt path can free the message frame.

Queued firmware work is centralized in `_mpt3sas_fw_work()`. It removes the work item from the driver list, drops ignored work when host removal or PCI error recovery is active, then dispatches by `fw_event->event`. Topology add handlers can return a retry request; in those cases the work item is requeued after 1000 ms and the current-event pointer is cleared without final `fw_event_work_put()`. The reset-recovery pseudo-event `MPT3SAS_REMOVE_UNRESPONDING_DEVICES` waits for SCSI host recovery to clear, removes objects not marked responding, cleans dirty virtual PHY/port entries, updates queue depths on gen35 controllers, rescans devices from config pages, completes driver-load scanning if needed, and recalculates NVMe shutdown latency.

PCIe topology handling decodes per-port `PortStatus`. Link-rate-change events call `_scsih_pcie_check_device()` and can be converted into add events when a pending OS add exists but no device object is found. Add events call `_scsih_pcie_add_device()` and use `fw_event->retries[i]` to defer busy devices. Not-responding events remove by handle. `_scsih_pcie_add_device()` reads PCIe device pages, validates presence/access status and device type, skips duplicates, optionally reads PCIe device page 2 for NVMe reset timeout and maximum transfer metadata, waits for devices to become ready when configured, creates a `_pcie_device`, fills topology/enclosure/NVMe fields, and appends it to either the init list or active list depending on discovery state.

SAS broadcast primitive handling blocks all I/O, walks outstanding SCSI I/O under `scsi_lookup_lock`, issues QUERY_TASK TM requests for non-volume, non-RAID-component, non-PCIe SAS devices, aborts tasks still owned outside the IOC/target, retries bounded loops for transient failures, then unblocks devices unless host recovery is active. `broadcast_aen_busy` and `broadcast_aen_pending` coordinate nested broadcast AENs.

Integrated RAID event flow maps IR configuration and state events to SCSI/transport visibility changes. Volume create/add events allocate `_raid_device` objects and optionally call `scsi_add_device()`. Volume delete/remove events mark target-private data deleted, remove list objects, and remove SCSI targets. Physical disk hide/expose/add/delete paths update `pd_handles`, volume associations, `MPT_TARGET_FLAGS_RAID_COMPONENT`, IR fastpath state, transport links, and SCSI reprobe visibility. Volume and physical-disk state events add devices when firmware reports online/degraded/optimal-style states and remove volumes on missing/failed states.

Reset done handling uses a two-phase reconciliation. `_scsih_prep_device_scan()` first marks every target as deleted. The search functions enumerate config pages for SAS end devices, PCIe devices, RAID volumes, and expanders, marking matching in-memory objects as `responding`, clearing deletion/TM-busy flags, refreshing changed handles, enclosure metadata, and link information. `_scsih_remove_unresponding_devices()` then prunes any still-unmarked devices/expanders/volumes and unblocks all devices. `_scsih_scan_for_devices_after_reset()` reads expander, physical disk, volume, SAS end-device, and PCIe device config pages to add objects missing after reset, retrying add helpers for busy devices.

Driver probe flow is `_mpt3sas_init()` -> `pci_register_driver()` -> `_scsih_probe()`. Module init attaches SAS and RAID transport templates subject to `hbas_to_enumerate`, registers callback handlers and debugfs, initializes control support, then registers the PCI driver. `_scsih_probe()` classifies the PCI device into MPI2/MPI25/MPI26, allocates the correct SCSI host template, initializes many `MPT3SAS_ADAPTER` fields, locks, lists, queue/protection parameters, firmware event workqueue, host tagset and queue-map settings, attaches base resources, configures drive hiding, adds the SCSI host, starts scanning, and sets up debugfs. Failure labels unwind base attachment, workqueue allocation, global IOC list membership, and the SCSI host reference.

SCSI scan flow starts with `scsih_scan_start()`, which enables diagnostic buffers and issues `mpt3sas_port_enable()` unless discovery is disabled. `scsih_scan_finished()` polls for port-enable completion, IOC fault/coredump, reset, timeout, and start-scan failure. On success it calls `_scsih_complete_devices_scanning()`, which moves init-list devices into SCSI/SAS visibility through `_scsih_probe_devices()`, starts the watchdog, and clears `is_driver_loading`.

Removal and shutdown flow first sets `ioc->remove_host`, pauses or flushes work as needed, cleans the firmware-event queue and workqueue, restores IOC page 1 for Aero IOC, performs IR/NVMe shutdown as appropriate, removes SAS/RAID/PCIe targets and ports, frees port/PHY data, detaches base resources, releases control/debugfs state, removes the IOC from the global list, and drops the SCSI host reference. Shutdown additionally masks interrupts, stops watchdog, does a soft reset, frees IRQs, and disables MSI-X.

Power-management and PCI error flows block SCSI where needed, stop/start the watchdog, free or remap resources, trigger hard resets on resume/slot reset, and coordinate `pci_error_recovery` so event paths ignore work while PCI recovery owns the device.

## State And Data Effects

Important `MPT3SAS_ADAPTER` fields mutated in this chunk include:

- Device collections: `sas_device_list`, `sas_device_init_list`, `pcie_device_list`, `pcie_device_init_list`, `raid_device_list`, `sas_expander_list`, `enclosure_list`, `port_table_list`, and `sas_hba.sas_port_list`.
- Device identity counters and configuration: `sas_id`, `pcie_target_id`, `max_shutdown_latency`, `max_nvme_qd`, queue-depth limits, `hba_mpi_version_belonged`, `is_gen35_ioc`, `is_aero_ioc`, `is_warpdrive`, `is_mcpu_endpoint`, `hide_drives`, `hide_ir_msg`, `multipath_on_hba`, `combined_reply_queue`, `combined_reply_index_count`, and `drv_support_bitmap`.
- Recovery/control flags: `remove_host`, `pci_error_recovery`, `shost_recovery`, `start_scan`, `start_scan_failed`, `wait_for_discovery_to_complete`, `is_driver_loading`, `broadcast_aen_busy`, `broadcast_aen_pending`, and `current_event`.
- Command state: `scsih_cmds.status/smid/done/reply`, `tm_cmds.status/smid/done/reply`, `port_enable_cmds.status`.
- Bitmaps: `pend_os_device_add`, `device_remove_in_progress`, and `pd_handles`.
- Workqueue and callback indices: `firmware_event_thread`, `scsi_io_cb_idx`, `tm_cb_idx`, `ctl_cb_idx`, `base_cb_idx`, `port_enable_cb_idx`, `transport_cb_idx`, `scsih_cb_idx`, `config_cb_idx`, `tm_tr_cb_idx`, `tm_tr_volume_cb_idx`, and `tm_sas_control_cb_idx`.

Object-level state effects include setting `_sas_device`, `_pcie_device`, `_raid_device`, `_sas_node`, and `MPT3SAS_TARGET` fields such as `responding`, `deleted`, `tm_busy`, `handle`, `access_status`, `slot`, `enclosure_handle`, `enclosure_logical_id`, `enclosure_level`, `connector_name`, `volume_handle`, `volume_wwid`, `percent_complete`, `reset_timeout`, `shutdown_latency`, `nvme_mdts`, and RAID-component/PCIe/volume flags.

External side effects include SCSI target/device add/remove/reprobe operations, SAS transport port add/remove/link updates, RAID class/transport registration, PCI driver registration, PCI resource mapping/freeing, interrupt masking/freeing, MSI-X disable, watchdog start/stop, hard/soft IOC reset, debugfs setup/teardown, and kernel logging.

Concurrency is managed with adapter spinlocks (`sas_device_lock`, `pcie_device_lock`, `raid_device_lock`, `sas_node_lock`, `scsi_lookup_lock`, `fw_event_lock`, `gioc_lock`) and mutexes (`scsih_cmds.mutex`, `tm_cmds.mutex`). Some list removals intentionally move objects to temporary lists before running removal functions outside locks.

## Dependencies

This chunk depends heavily on earlier definitions in the same file and on mpt3sas subsystem headers:

- Data types: `struct MPT3SAS_ADAPTER`, `struct fw_event_work`, `struct _sas_device`, `struct _pcie_device`, `struct _raid_device`, `struct _sas_node`, `struct _sas_port`, `struct _enclosure_node`, `struct hba_port`, `struct MPT3SAS_TARGET`, `struct MPT3SAS_DEVICE`, and `struct scsiio_tracker`.
- MPI request/reply/event/config structures and constants: SAS, PCIe, IR, enclosure, topology, event, RAID action, IO unit control, IOC status, IOC facts, PCI IDs, and device page constants from MPI headers.
- Earlier local helpers: reference helpers for SAS/PCIe device objects, `_scsih_fw_event_add/del/requeue/cleanup`, `_scsih_add_device()`, `_scsih_remove_device()`, `_scsih_pcie_device_add/init_add/remove/remove_by_handle/remove`, `_scsih_device_remove_by_handle()`, `_scsih_sas_device_remove()`, `_scsih_sas_topology_change_event()`, `_scsih_check_topo_delete_events()`, `_scsih_check_pcie_topo_remove_events()`, `_scsih_check_ir_config_unhide_events()`, `_scsih_check_volume_delete_events()`, `_scsih_wait_for_target_to_become_ready()`, `_scsih_is_end_device()`, `_scsih_is_nvme_pciescsi_device()`, `mpt3sas_scsih_is_pcie_scsi_device()`, boot-device selection, queue-depth callbacks, TM completion callbacks, and SCSI command completion callbacks.
- Base/config/transport/control APIs from sibling mpt3sas files: `mpt3sas_base_*`, `mpt3sas_config_*`, `mpt3sas_transport_*`, `mpt3sas_ctl_*`, `mpt3sas_trigger_event()`, `mpt3sas_process_trigger_data()`, and `mpt3sas_init_warpdrive_properties()`.
- Linux kernel subsystems: SCSI mid-layer (`scsi_add_device`, `scsi_remove_target`, `scsi_scan_host`, `scsi_block_requests`, `scsi_unblock_requests`, `scsi_host_template`), SAS transport (`sas_attach_transport`, `sas_remove_host`, `sas_release_transport`), RAID class (`raid_class_attach`, `raid_class_release`), PCI core and PCI error recovery, workqueues, completions, krefs, lists, spinlocks, mutexes, blk-mq queue mapping, module init/exit, and power-management macros.
- Module parameters and global values declared earlier in the file: `disable_discovery`, `issue_scsi_cmd_to_bringup_drive`, `missing_delay`, `diag_buffer_enable`, `hbas_to_enumerate`, `multipath_on_hba`, `host_tagset_enable`, `max_lun`, `max_sectors`, `prot_mask`, `enable_sdev_max_qd`, `mpt2_ids`, `mpt3_ids`, and transport/RAID template pointers.

## Risks And Invariants

- The first visible line is inside `_scsih_sas_device_status_change_event_debug()`. Any chunk-local analysis must account for the missing switch/function opener above line 8938.
- PCIe add/remove paths depend on refcount correctness around `pcie_device_get/put()` and list ownership. Several paths remove from lists and then call removal functions outside locks; changing that ordering can introduce use-after-free, double-put, or deadlock bugs.
- `_scsih_pcie_device_remove_from_sml()` skips `scsi_remove_target()` for `MPI26_PCIEDEV0_ASTATUS_DEVICE_BLOCKED`, so blocked devices can remain internal-only. Callers must preserve this distinction.
- `_scsih_pcie_check_device()` assumes `pcie_device->starget` is valid when the handle changes. If a listed object can exist without `starget`, this path would dereference a null `starget`.
- `_scsih_sas_broadcast_primitive_event()` releases and reacquires `scsi_lookup_lock` around TM commands while using `scmd`, `sdev`, and tracker state. The surrounding SCSI command lifetime rules are an important hidden invariant from earlier code.
- Reset reconciliation uses `responding` as a transient mark bit. Search functions must run before `_scsih_remove_unresponding_devices()`, and successful paths must reset marks back to `0`; otherwise devices can be wrongly retained or removed after reset.
- `mpt3sas_scsih_clear_outstanding_scsi_tm_commands()` frees SMIDs and completes waiters for pending internal commands. Callers must ensure command frames are not subsequently completed as normal without respecting `MPT3_CMD_RESET`.
- Firmware-event allocation handles SAS topology retry allocation by freeing `fw_event->event_data` before `fw_event_work_put()`, while PCIe topology failure only calls `fw_event_work_put()`. The ownership contract of `alloc_fw_event_work()` and `fw_event_work_put()` is therefore sensitive to local changes.
- `mpt3sas_scsih_event_callback()` does some state mutation in interrupt context (`broadcast_aen_busy`, pending counters, topology prechecks, SAS TM busy updates). Any added blocking operation or sleeping allocation here would be unsafe.
- Several loops over firmware config pages are intentionally open-ended until config access fails or IOC status stops being success. Broken firmware, stale handles, or incorrect next-handle updates can produce long scans or missed devices.
- `_scsih_create_enclosure_list_after_reset()` frees the old enclosure list, then returns on the first config-page failure. A partial rebuild leaves later enclosure-dependent metadata unresolved.
- IR volume/PD handling assumes firmware reason/state codes map cleanly to SCSI visibility. Foreign configs, WarpDrive mode, and low/high volume mapping affect whether SAS or RAID devices are exposed first.
- Shutdown and remove destroy the firmware workqueue after cleanup. Workqueue pointers are nulled under `fw_event_lock`; event producers must honor that state to avoid queueing after teardown.
- `_scsih_probe()` has many failure labels and early returns. Any new allocation or registration must be paired with the correct unwind path, especially after adding the IOC to `mpt3sas_ioc_list`.
- `scsih_scan_finished()` times out port enable after 300 seconds and can mark `remove_host` on start-scan failure. Changing its return behavior changes SCSI mid-layer discovery completion semantics.
- Host tagset queue mapping depends on `reply_queue_count`, `iopoll_q_start_index`, and `high_iops_queues`. Invalid values can produce zero queues and trigger `BUG_ON()` in the default map.
- PCI ID classification in `_scsih_determine_hba_mpi_version()` and `mpt3sas_pci_table` must stay aligned. A table entry without matching version classification will probe then fail with `-ENODEV`; classification without a table entry will not bind.
- Module exit releases RAID/SAS transport templates according to `hbas_to_enumerate`. Init failure paths do not mirror every later init step in a single place, so transport-template unwind order is important.

## Unresolved Cross-Chunk References

- The start of `_scsih_sas_device_status_change_event_debug()` is in the previous chunk. Its full switch over SAS device status reason codes begins before line 8938.
- Core device object definitions, refcount helpers, list add/remove helpers, event work allocation, and most SCSI command/TM handling are defined earlier in this file and are required to prove memory lifetime and lock ordering.
- `_scsih_sas_topology_change_event()`, topology precheck helpers, and SAS add/remove helpers are outside this range, so SAS topology behavior is only visible here through the central firmware-event dispatcher.
- The hardware-facing semantics of MPI constants and config pages come from MPI headers outside this file. This chunk shows how values are used but not their bit layouts beyond visible masks and names.
- `mpt3sas_base_*`, `mpt3sas_config_*`, `mpt3sas_transport_*`, and `mpt3sas_ctl_*` implementations are in sibling source files; return-code, locking, and sleeping-context guarantees are not fully visible here.
- Callback functions registered in `scsih_init()` (`_scsih_io_done`, `_scsih_tm_done`, `_scsih_done`, transport/control/config completions, TM transport completions) are defined outside this chunk, so completion ownership is inferred but not proven locally.
- Module parameters and global transport template declarations are above this range. This chunk consumes them in probe/init/scan paths but does not show their declarations or validation.
- SCSI mid-layer and PCI core call ordering is external. The chunk assumes standard Linux driver lifecycle ordering for probe, scan, remove, shutdown, suspend/resume, and PCI error recovery callbacks.
