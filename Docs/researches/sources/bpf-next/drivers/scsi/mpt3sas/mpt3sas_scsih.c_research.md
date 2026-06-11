# Research: sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_scsih.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_scsih.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_scsih.c/chunk-40680ad5cb2b-00001-of-00002_research.md` |
| 2 | 262144-416495 | `Docs/researches/chunks/sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_scsih.c/chunk-40680ad5cb2b-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-40680ad5cb2b-00001-of-00002`

## `sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_scsih.c`

Partial view of the MPT3SAS SCSI host-layer driver for LSI/Avago/Broadcom SAS/SATA/NVMe/RAID controllers. This chunk covers module parameters, device/target bookkeeping, SCSI command submission/completion, task management, firmware event queuing, topology handling, SAS host/port refresh, expander/device add/remove, RAID transport hooks, and internal discovery SCSI commands.

Important configuration includes `RAID_CHANNEL`, `PCIE_CHANNEL`, `MPT3_MAX_LUNS`, `MPT3SAS_MAX_LUN`, and module params such as `logging_level`, `max_sectors`, `missing_delay`, `max_lun`, `hbas_to_enumerate`, `diag_buffer_enable`, `disable_discovery`, `prot_mask`, `enable_sdev_max_qd`, `issue_scsi_cmd_to_bringup_drive`, `multipath_on_hba`, `host_tagset_enable`, and `command_retry_count`. These control discovery behavior, queue depth, protection capabilities, logging, multipath, and internal readiness probing.

Key local/global symbols include `mpt3sas_ioc_list` plus `gioc_lock`, many callback index globals (`scsi_io_cb_idx`, `tm_cb_idx`, `scsih_cb_idx`, etc.), RAID templates, `enum device_responsive_state`, `struct fw_event_work`, `struct _scsi_io_transfer`, and `struct sense_info`. The code relies heavily on adapter-private state in `struct MPT3SAS_ADAPTER`, plus `_sas_device`, `_pcie_device`, `_raid_device`, `_sas_node`, `hba_port`, `virtual_phy`, `MPT3SAS_TARGET`, and `MPT3SAS_DEVICE`.

The main SCSI integration points visible here are `scsih_qcmd`, `scsih_abort`, `scsih_dev_reset`, `scsih_target_reset`, `scsih_host_reset`, `scsih_target_alloc/destroy`, `scsih_sdev_init/destroy`, `scsih_sdev_configure`, `scsih_change_queue_depth`, and `scsih_bios_param`. `scsih_qcmd` builds MPI SCSI I/O requests, maps DMA direction, sets queue/TLR/NCQ priority flags, handles EEDP setup, chooses fast path/direct I/O paths, and submits via IOC-specific `put_smid_*` callbacks. `_scsih_io_done` translates firmware replies into Linux SCSI results, copies autosense, handles EEDP errors, SMART predicted faults, retry cases, direct-I/O fallback, and SCSI residuals.

Task-management flow is centered on `mpt3sas_scsih_issue_tm` and `mpt3sas_scsih_issue_locked_tm`. It allocates high-priority SMIDs, sends MPI task management requests, waits on completions, handles IOC fault/coredump reset paths, maps reset outcomes by checking outstanding SCSI lookup entries, and serializes through `ioc->tm_cmds.mutex`. Removal handshakes use `_scsih_tm_tr_send`, `_scsih_tm_tr_complete`, `_scsih_sas_control_complete`, delayed target-reset lists, and delayed SAS IO Unit Control commands.

Device discovery and topology handling are broad. SAS devices are searched and refcounted by target, rphy, SAS address+port, or handle. PCIe devices are searched by WWID, id/channel, handle, or target. RAID devices are searched by id/channel, handle, or WWID. `_scsih_add_device`, `_scsih_check_device`, `_scsih_remove_device`, `_scsih_sas_device_add/init_add/remove`, `_scsih_pcie_device_add/init_add/remove`, and `_scsih_raid_device_add/remove` maintain kernel lists and synchronize with SCSI transport/SML. `_scsih_sas_topology_change_event` refreshes host links, handles expander add/remove, retries busy device adds, blocks/unblocks devices, and converts some PHY change cases into add events.

Firmware events are represented by refcounted `fw_event_work` objects. `_scsih_fw_event_add`, `_scsih_fw_event_requeue`, `_scsih_fw_event_del_from_list`, `dequeue_next_fw_event`, and `_scsih_fw_event_cleanup_queue` manage queued/delayed work on `ioc->firmware_event_thread`. Synthetic events include trigger diagnostic processing, PFA LED activation, port-enable completion, and removing unresponsive devices.

Dependencies visible in this chunk are Linux SCSI mid-layer APIs, libsas transport, blk-mq tag lookup, PCI/device APIs, workqueues, krefs, spinlocks/mutexes/completions, DMA coherent buffers, RAID class helpers, endian conversion helpers, and many MPI2/MPI25/MPI26 firmware structures/constants from `mpt3sas_base.h` and related headers. Firmware configuration access is abstracted through `mpt3sas_config_get_*` calls; request submission and SMID management are delegated to `mpt3sas_base_*` helpers and IOC method pointers.

Notable risks in the visible code are mostly lifetime and concurrency related. Many helper names document lock expectations, and misuse would be dangerous because list membership and refcounts are coupled. In `scsih_sdev_configure`, the visible code calls `sas_device_put(sas_device)` and unlocks before later passing `&sas_device->ssd_device` to `_scsih_ata_pass_thru_idd`, which is a suspicious use-after-put pattern in this partial view. In `_scsih_ublock_io_device_wait`, retry paths can `continue` before releasing a non-NULL `pcie_device`, suggesting a possible reference leak. Several paths use `GFP_ATOMIC`, delayed lists, and interrupt-context callbacks, so allocation failure handling and ordering are important. Some retry counters are shared across loops in ways worth auditing.

Study notes: understand the object ownership model first: `_sas_device`/`_pcie_device` references are acquired by `*_get` helpers and must be paired with puts, often under locks. Then trace one normal I/O path (`scsih_qcmd` to `_scsih_io_done`), one reset path (`scsih_abort` or `scsih_target_reset` to `mpt3sas_scsih_issue_tm`), and one hotplug path (`_scsih_sas_topology_change_event` to `_scsih_add_device` or `_scsih_device_remove_by_handle`). The chunk ends mid-way through `_scsih_sas_device_status_change_event_debug`, so later event handling, module registration, and host template definitions are not visible here.

### Chunk 2: `chunk-40680ad5cb2b-00002-of-00002`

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
