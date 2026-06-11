## `sources/bpf-next/drivers/scsi/ipr.c`

Partial view of the IBM Power RAID SCSI adapter driver. This chunk covers global/module configuration, chip register tables, error logging tables, command allocation/submission, HCAM async handling, dump collection, sysfs controls, SCSI mid-layer integration, interrupt handling, ERP/error recovery, adapter reset state machine, and early probe/allocation helpers.

**Purpose:** Implements a Linux SCSI host driver for IBM Power RAID/SCSI adapters. It bridges SCSI mid-layer requests to adapter IOARCB commands, manages DMA command blocks and HRRQs, handles adapter async notifications, supports firmware download, dump capture, hotplug, and extensive reset/error recovery.

**Important symbols/configuration:**
- Module parameters: `max_speed`, `log_level`, `fastfail`, `transop_timeout`, `debug`, `dual_ioa_raid`, `max_devs`, `number_of_msix`, `fast_reboot`.
- Hardware tables: `ipr_chip_cfg[]` maps register offsets/limits per chip family; `ipr_chip[]` maps PCI vendor/device IDs to SIS32/SIS64 and PCI/MMIO reset behavior.
- Error/VPD tables: `ipr_error_table[]` maps IOASC values to log behavior/messages; `ipr_ses_table[]` limits SCSI speeds for known enclosures.
- Core queues/objects: `ipr_ioa_cfg`, `ipr_cmnd`, `ipr_hrr_queue`, `ipr_resource_entry`, `ipr_hostrcb`, DMA-backed IOARCB/IOASA/IOADL structures.
- SCSI host template: `driver_template` wires `queuecommand`, EH handlers, device init/config/destroy, scan completion, queue depth, BIOS geometry, and sysfs groups.
- Sysfs attributes include adapter `fw_version`, `log_level`, `run_diagnostics`, `online_state`, `reset_host`, `update_fw`, `fw_type`, `iopoll_weight`, async error log, optional dump/trace, and per-device resource metadata/raw mode.

**Dependencies:** Linux kernel PCI, DMA, SCSI mid-layer, block queue limits, firmware loader, workqueues, timers, spinlocks, waitqueues, IRQ/MSI-X, `irq_poll`, sysfs attributes/bin attributes, endian helpers, and driver-local declarations/macros in `ipr.h`.

**Integration role:** This file is the central driver implementation. It registers the adapter as a SCSI host, discovers resources from adapter config tables, maps adapter resources to `scsi_device`s, submits SCSI CDBs through adapter command blocks, handles completions from HRRQs, and coordinates resets with PCI error recovery. It also exposes operational controls and diagnostics through sysfs.

**Notable flows:**
- Command path: `ipr_queuecommand()` selects HRRQ, allocates `ipr_cmnd`, builds SIS32/SIS64 IOADL via `ipr_build_ioadl*()`, queues pending command, and rings `ioarrin_reg`.
- Completion path: `ipr_isr()`/`ipr_isr_mhrrq()` consume HRRQ entries with `ipr_process_hrrq()`, then call `fast_done`, usually `ipr_scsi_done()`.
- Error path: `ipr_scsi_done()` routes failed commands to `ipr_erp_start()`, which may generate sense data, fetch autosense/request sense, cancel queues, report bus resets, or complete with DID status.
- Reset path: `ipr_initiate_ioa_reset()` enters a job-step state machine beginning around shutdown/alert/BIST/config restore/enable/inquiry/config-table scan.
- Async path: `ipr_send_hcam()` posts HCAMs; `ipr_process_error()` logs adapter errors and recycles buffers; `ipr_process_ccn()` updates resources and schedules SCSI add/remove work.
- Dump path: under `CONFIG_SCSI_IPR_DUMP`, SDT-based adapter dump memory is allocated, fetched via mailbox/register mechanisms, exposed through a bin sysfs attribute, and kref-managed.

**Risks/study notes:**
- Heavy lock choreography: host lock and per-HRRQ locks are mixed with timers, completions, workqueues, and interrupt context. Deadlock/order assumptions are critical.
- DMA/endian correctness is central: SIS32 and SIS64 paths use different IOADL layouts, register widths, and address fields.
- Reset state machine is complex and reentrant-aware; nested reset handling depends on `reset_cmd`, `in_reset_reload`, `sdt_state`, retry counters, and pending queues.
- Sysfs write paths can trigger reset, diagnostics, firmware download, raw mode changes, and polling changes; permission checks vary by attribute.
- Some visible code assumes prior validation from hardware buffers, for example mode page parsing and HCAM overlay dispatch. Bounds are sometimes capped, but many structures are hardware-defined.
- The chunk ends mid-function at `ipr_wait_for_pci_err_recovery`, so probe registration, PCI ID table, module init/exit, and later teardown logic are not visible here.
