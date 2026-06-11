# Research: sources/bpf-next/drivers/scsi/smartpqi/smartpqi_init.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/scsi/smartpqi/smartpqi_init.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/scsi/smartpqi/smartpqi_init.c/chunk-d85a69918f1e-00001-of-00002_research.md` |
| 2 | 262144-315785 | `Docs/researches/chunks/sources/bpf-next/drivers/scsi/smartpqi/smartpqi_init.c/chunk-d85a69918f1e-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d85a69918f1e-00001-of-00002`

## `sources/bpf-next/drivers/scsi/smartpqi/smartpqi_init.c`

**Purpose:** Partial view of the SmartPQI SCSI driver initialization and core runtime path for Microchip PQI storage controllers. This chunk covers module metadata, controller mode transitions, queue setup, interrupt handling, SCSI device discovery, RAID/AIO I/O submission, error handling, task management, sysfs/ioctl interfaces, firmware feature negotiation, OFA reset flow, and controller offline handling.

**Important symbols/configuration:** Defines driver version `2.1.36-026`, module params such as `disable_heartbeat`, `disable_ctrl_shutdown`, `lockup_action`, `expose_ld_first`, `hide_vsep`, `disable_managed_interrupts`, and `ctrl_ready_timeout`. Core state flows through `struct pqi_ctrl_info`, `struct pqi_scsi_dev`, `struct pqi_io_request`, queue groups, event queues, firmware feature tables, RAID maps, and host-memory descriptors. SCSI integration is via `pqi_driver_template`, with queueing in `pqi_scsi_queue_command`, EH handlers, ioctl support, device attrs, and host attrs.

**Dependencies:** Heavy kernel/SCSI/PCI/DMA integration: `scsi_host`, `scsi_cmnd`, blk-mq tags, SAS transport helpers, PCI MSI-X/INTx, coherent DMA, timers/workqueues/completions, sysfs attributes, cciss ioctl structs, endian/unaligned helpers, and SIS/PQI protocol definitions from `smartpqi.h` and `smartpqi_sis.h`.

**Integration role:** The file is the visible center of controller bring-up. `pqi_ctrl_init()` transitions SIS to PQI mode, allocates admin/operational queues, enables interrupts/events, negotiates firmware features, registers with SCSI, starts heartbeat/time workers, and scans devices. Runtime I/O chooses RAID path, AIO path, or RAID-bypass mapping based on device type, RAID map, stream detection, encryption limits, and firmware capabilities. Event/OFA paths schedule rescans, disable bypass, quiesce/unquiesce I/O, and restart the controller.

**Risks:** This code is concurrency-sensitive: request refcounts, queue ring indexes, `host_scribble` completions, scan/reset/OFA mutexes, and controller offline paths must remain consistent. DMA mapping/unmapping and SG chain construction are correctness-critical. Endian/unaligned access is pervasive and should not be simplified casually. `pqi_submit_raid_request_synchronous()` visibly calls `pqi_wait_for_completion_io()` without assigning its return value, which is worth studying in context. `pqi_get_device_lists()` logs physical/logical report failures but overwrites `rc`, which may be intentional degradation or a subtle error path. AIO data-direction encoding appears asymmetric versus RAID path, so verify firmware semantics before changing. The chunk ends mid-function in `pqi_take_ctrl_devices_offline()`, so teardown behavior is incomplete here.

**Study notes:** Start with `pqi_ctrl_init()` for lifecycle, then `pqi_scsi_queue_command()` for steady-state I/O routing. For discovery, follow `pqi_scan_scsi_devices()` → `pqi_update_scsi_devices()` → `pqi_update_device_list()`. For bypass behavior, study `pqi_get_raid_bypass_status()`, `pqi_get_raid_map()`, and `pqi_raid_bypass_submit_scsi_cmd()`. Public ABI surfaces include cciss-compatible ioctls, module parameters, and sysfs attributes such as `lockup_action`, `enable_r5_writes`, `ssd_smart_path_enabled`, `raid_bypass_cnt`, and `sas_ncq_prio_enable`.

### Chunk 2: `chunk-d85a69918f1e-00002-of-00002`

## `sources/bpf-next/drivers/scsi/smartpqi/smartpqi_init.c`

Partial view of the SmartPQI SCSI PCI driver tail. This chunk covers PCI probe/remove/shutdown, power-management callbacks, module init/exit, PCI ID matching, and compile-time ABI/layout checks.

**Purpose:** Registers the SmartPQI PCI driver, binds supported Microchip/Adaptec-family storage controllers, initializes/removes controller state, handles shutdown/suspend/resume paths, and verifies hardware-facing structure layouts with `BUILD_BUG_ON`.

**Important symbols/configuration:**
- `pqi_pci_probe()` logs controller identity, optionally rejects wildcard PCI matches via `pqi_disable_device_id_wildcards`, assigns a NUMA node, allocates `pqi_ctrl_info`, then calls `pqi_pci_init()` and `pqi_ctrl_init()`.
- `pqi_pci_remove()` distinguishes surprise vs graceful removal by reading `PCI_SUBSYSTEM_VENDOR_ID`; graceful removal attempts `pqi_flush_cache(..., RESTART)`.
- `pqi_shutdown()` blocks SCSI/controller requests, waits for quiescence, flushes cache with `RESTART` or `SHUTDOWN`, asserts no pending commands, resets the controller, then unblocks device reset.
- `pqi_suspend_or_freeze()`, `pqi_resume_or_restore()`, `pqi_freeze()`, `pqi_thaw()`, and `pqi_poweroff()` implement `CONFIG_PM` behavior.
- `pqi_process_lockup_action_param()` maps module parameter text to lockup action; invalid values warn.
- `pqi_process_ctrl_ready_timeout_param()` clamps `pqi_ctrl_ready_timeout_secs` to 30 seconds through 30 minutes and mirrors it to `sis_ctrl_ready_timeout_secs`.
- `pqi_pci_id_table[]` is a large static allowlist of supported subsystem vendor/device IDs, ending with a wildcard `PCI_ANY_ID` match.
- `pqi_pci_driver` connects kernel PCI hooks: `.probe`, `.remove`, `.shutdown`, and optional `.driver.pm`.
- `pqi_init()` verifies layouts, attaches SAS transport, processes module params, and registers the PCI driver.
- `pqi_cleanup()` unregisters PCI driver and releases SAS transport.
- `pqi_verify_structures()` enforces offsets/sizes for PQI/SIS registers, IU headers, admin requests/responses, RAID/AIO request/response structs, event structs, task management structs, BMIC structs, and queue-size/alignment constants.

**Dependencies visible in chunk:**
- Linux PCI driver core: `struct pci_driver`, `pci_register_driver()`, `pci_unregister_driver()`, `MODULE_DEVICE_TABLE`, `PCI_DEVICE_SUB`, `pci_get_drvdata()`, `pci_read_config_word()`.
- Linux device/PM infrastructure: `struct dev_pm_ops`, `to_pci_dev()`, `CONFIG_PM`.
- SCSI/SAS integration: `sas_attach_transport()`, `sas_release_transport()`, `pqi_sas_transport_functions`.
- Kernel diagnostics and compile-time checking: `dev_info`, `dev_warn`, `dev_err`, `pr_info`, `pr_warn`, `WARN_ON`, `BUILD_BUG_ON`, `offsetof`, `sizeof_field`.
- Driver-internal controller lifecycle helpers such as `pqi_alloc_ctrl_info()`, `pqi_pci_init()`, `pqi_ctrl_init()`, `pqi_remove_ctrl()`, `pqi_flush_cache()`, IRQ helpers, request blocking/unblocking helpers, and reset/quiesce helpers.

**Integration role:** This is the module’s PCI/kernel boundary. It exposes the driver to PCI matching, creates controller instances during probe, tears them down during remove, participates in system shutdown and power transitions, and guards binary compatibility between C structs and the controller firmware/hardware ABI.

**Risks and sharp edges:**
- The wildcard PCI table entry broadens matching; the module parameter `pqi_disable_device_id_wildcards` exists to prevent probing devices matched only by wildcards.
- Shutdown/suspend paths rely on strict ordering: block requests, quiesce, flush cache, stop/free IRQs or reset. Reordering could risk data loss or active command races.
- `pqi_crash_if_pending_command()` deliberately uses contradictory `WARN_ON(scmd != NULL)` and `WARN_ON(scmd == NULL)` when any referenced request remains, guaranteeing a warning for any pending command type.
- `pqi_suspend_or_freeze()` ignores the return value from `pqi_flush_cache()`, unlike remove/shutdown paths.
- Structure layout checks are extensive; changing packed structs, field types, constants, or compiler packing assumptions can break build-time ABI assertions.

**Study notes:**
- Read this chunk as lifecycle glue rather than core I/O logic.
- The PCI ID table is operationally important: supported hardware is encoded directly here.
- `pqi_verify_structures()` is the key ABI map for learning the PQI protocol surfaces used by the driver.
- The suspend/resume split matters: freeze skips cache flushing, suspend performs it, and resume/restore reruns controller resume initialization after IRQ setup.
