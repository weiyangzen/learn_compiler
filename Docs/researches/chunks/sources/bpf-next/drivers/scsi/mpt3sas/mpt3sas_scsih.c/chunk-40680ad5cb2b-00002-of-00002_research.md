## `sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_scsih.c`

This chunk covers the later half of the `mpt3sas` SCSI host driver: firmware event handling, SAS/PCIe/NVMe/RAID device lifecycle, reset recovery, PCI probe/remove/shutdown/suspend paths, SCSI host templates, PCI IDs, and module init/exit.

Purpose:
- Maintains SCSI-visible devices behind Broadcom/LSI MPT SAS HBAs.
- Translates firmware events into SCSI mid-layer, SAS transport, RAID transport, and internal device-list updates.
- Handles SAS, PCIe/NVMe, Integrated RAID volumes, physical disks, expanders, enclosures, resets, shutdown, suspend/resume, and PCI error recovery.

Important symbols and flows:
- PCIe/NVMe device handling:
  - `_scsih_check_pcie_access_status()` maps MPI26 PCIe access status values to success/failure and logs NVMe discovery errors.
  - `_scsih_pcie_add_device()` reads PCIe Device Page 0/2, validates presence/access/device type, waits for readiness when configured, allocates `_pcie_device`, fills WWID, handle, enclosure, MDTS, reset timeout, shutdown latency, and adds it to init or active lists.
  - `_scsih_pcie_topology_change_event()` handles add/remove/link-change entries and requeues events when devices are busy.
  - `_scsih_pcie_device_status_change_event()` toggles target `tm_busy` around internal reset events.
  - `_scsih_nvme_shutdown()` sends `MPI26_CTRL_OP_SHUTDOWN` using IO Unit Control, waiting up to `ioc->max_shutdown_latency`.

- SAS and enclosure event handling:
  - `_scsih_sas_device_status_change_event()` toggles `tm_busy` for SAS internal reset/complete events, gated by MPI revision.
  - `_scsih_sas_enclosure_dev_status_change_event()` creates/removes `_enclosure_node` entries from enclosure events.
  - `_scsih_sas_broadcast_primitive_event()` blocks all IO, queries outstanding SAS commands, aborts those no longer owned by IOC/target, retries, then unblocks IO.
  - `_scsih_sas_discovery_event()` logs discovery and adds SAS host phys on initial discovery.

- RAID / IR handling:
  - `_scsih_ir_fastpath()` issues RAID action `MPI2_RAID_ACTION_PHYSDISK_HIDDEN`.
  - `_scsih_sas_volume_add/delete()` manage `_raid_device` objects and SCSI registration/removal.
  - `_scsih_sas_pd_hide/expose/add/delete()` toggle physical disk visibility and RAID component flags.
  - `_scsih_sas_ir_config_change_event()`, `_scsih_sas_ir_volume_event()`, `_scsih_sas_ir_physical_disk_event()`, and `_scsih_sas_ir_operation_status_event()` respond to IR config/state/progress events.
  - `_scsih_ir_shutdown()` sends `MPI2_RAID_ACTION_SYSTEM_SHUTDOWN_INITIATED`.

- Reset recovery:
  - `_scsih_prep_device_scan()` marks existing targets deleted before scan.
  - `_scsih_create_enclosure_list_after_reset()` rebuilds enclosure list from config pages.
  - `_scsih_search_responding_*()` scans firmware config pages for SAS, PCIe, RAID, and expander devices and marks matching local objects as responding.
  - `_scsih_remove_unresponding_devices()` prunes devices not marked responding, cleans init lists, removes SCSI/SAS transport state, and unblocks IO.
  - `_scsih_scan_for_devices_after_reset()` performs full post-reset discovery: host refresh, expanders, IR physical disks, volumes, SAS end devices, and PCIe end devices.
  - `mpt3sas_scsih_reset_done_handler()` sequences the reset-complete scan/mark/delete work.

- Firmware event pipeline:
  - `mpt3sas_scsih_event_callback()` runs in interrupt context, filters/handles urgent cases, allocates `fw_event_work`, copies event data, allocates retry arrays for topology events, and queues work.
  - `_mpt3sas_fw_work()` runs in worker context and dispatches events to SAS topology, PCIe topology, broadcast primitive, RAID, enclosure, discovery, and status handlers.
  - `_firmware_event_work()` and `_firmware_event_work_delayed()` are workqueue wrappers.

- Driver lifecycle:
  - `_scsih_probe()` selects MPI2/MPI25/MPI26 behavior from PCI device ID, allocates `Scsi_Host`, initializes adapter state, locks, lists, callback indexes, queue configuration, DIF/DIX protection, workqueue, attaches base resources, registers host, starts scan, and debugfs.
  - `scsih_remove()` tears down workqueue, RAID/NVMe/SAS devices, transport ports, HBA phys, base/ctl state, and global IOC list.
  - `scsih_shutdown()` performs IR and NVMe shutdown, masks interrupts, stops watchdog, resets IOC, and frees IRQ/MSI-X.
  - `scsih_suspend()` blocks requests, stops watchdog, performs NVMe shutdown, and frees resources.
  - `scsih_resume()` remaps resources, hard-resets IOC, unblocks requests, restarts watchdog.
  - PCI AER callbacks handle frozen/permanent channel states, slot reset, MMIO reenable, and resume.

Configuration and ABI-visible registration:
- `mpt2sas_driver_template` and `mpt3sas_driver_template` define SCSI host callbacks, queue limits, SG depth, command size, queue mapping, and polling support.
- `mpt2sas_raid_functions` and `mpt3sas_raid_functions` register RAID transport callbacks.
- `mpt3sas_pci_table[]` lists supported LSI/Broadcom/ATTO PCI vendor/device IDs for SAS2, SAS3, SAS3.5, secure/tampered/invalid variants, and Atlas PCIe switch management.
- `_mpt3sas_err_handler` wires PCI error recovery callbacks.
- `SIMPLE_DEV_PM_OPS` wires suspend/resume.
- `mpt3sas_driver` registers PCI probe/remove/shutdown/error/PM handlers.
- `_mpt3sas_init()` attaches SAS and RAID transport templates, initializes callbacks/control path, and registers PCI driver.
- `_mpt3sas_exit()` unregisters PCI driver and releases ctl/scsih resources.

Dependencies visible in this chunk:
- Linux SCSI mid-layer: `scsi_add_device`, `scsi_remove_target`, `scsi_block_requests`, `scsi_unblock_requests`, `scsi_host_template`, `Scsi_Host`.
- SAS transport and RAID transport class APIs.
- PCI core, PCI PM, PCI AER callbacks.
- blk-mq queue mapping APIs.
- mpt3sas internal base/config/transport/control APIs: `mpt3sas_config_get_*`, `mpt3sas_base_*`, `mpt3sas_transport_*`, `mpt3sas_ctl_*`.
- Firmware MPI structures/constants: `Mpi2*`, `Mpi25*`, `Mpi26*`, `MPI2_*`, `MPI25_*`, `MPI26_*`.
- Kernel synchronization and lifetime tools: spinlocks, mutexes, workqueues, completions, krefs, linked lists, bitmaps.

Risks and sharp edges:
- Many paths depend on precise lock/refcount discipline for `_sas_device`, `_pcie_device`, `_raid_device`, and `_sas_node`; several functions move list entries after dropping locks.
- Firmware event retry logic mutates event payload status fields and relies on per-entry retry arrays.
- Reset recovery intentionally ignores topology events during `shost_recovery`, then rebuilds state from config pages; inconsistencies between config pages and cached lists can cause stale or missing devices.
- Shutdown waits use fixed or firmware-derived timeouts; NVMe shutdown latency is accumulated from device Page 2 data.
- Broadcast primitive handling can retry loops repeatedly and blocks all devices while issuing task management commands.
- Some logging strings contain formatting oddities or typos, but they are not behaviorally significant in this view.
- `_scsih_sas_ir_operation_status_event()` uses a `static struct _raid_device *raid_device`; visible code does not require static storage and this is worth scrutiny for concurrency/readability.
- Several error exits after partial setup depend on later cleanup labels; probe/remove paths are sensitive to ordering.

Study notes:
- Read this chunk as the driver’s orchestration layer rather than low-level IO submission.
- Device identity differs by transport: SAS uses SAS address/port/slot/handle, PCIe uses WWID/slot/handle, RAID uses WWID/handle.
- The driver separates interrupt-context event capture from worker-context processing.
- Initial discovery and reset recovery share concepts but not identical paths: init queues devices on init lists, then probes; reset marks responding devices, removes missing ones, then scans for new ones.
- PCIe/NVMe support is integrated into the SCSI mid-layer using a distinct `PCIE_CHANNEL`, while SAS transport still manages SAS topology objects.
