# Research: sources/bpf-next/drivers/scsi/ipr.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/scsi/ipr.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/scsi/ipr.c/chunk-1a686a3b4d6c-00001-of-00002_research.md` |
| 2 | 262144-287753 | `Docs/researches/chunks/sources/bpf-next/drivers/scsi/ipr.c/chunk-1a686a3b4d6c-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-1a686a3b4d6c-00001-of-00002`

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

### Chunk 2: `chunk-1a686a3b4d6c-00002-of-00002`

## `sources/bpf-next/drivers/scsi/ipr.c`

This chunk covers the PCI/SCSI adapter lifecycle for the IBM Power RAID SCSI driver: interrupt vector setup, MSI/MSI-X validation, PCI probe/remove/shutdown paths, PCI ID registration, reboot notification, and module init/exit.

Important symbols and flows:

- `name_msi_vectors()` names each interrupt vector as `host<host_no>-<vec_idx>` for request_irq diagnostics.
- `ipr_request_other_msi_irqs()` registers MSI/MSI-X handlers for vectors `1..nvectors-1` using `ipr_isr_mhrrq`; vector 0 is handled separately.
- `ipr_test_intr()` and `ipr_test_msi()` implement a runtime MSI test. The driver requests vector 0, triggers/debug-acknowledges an interrupt, waits up to `HZ`, and falls back to legacy interrupts on `-EOPNOTSUPP`.
- `ipr_probe_ioa()` is the first-stage PCI probe and major initialization path. It allocates the `Scsi_Host`, initializes `ipr_ioa_cfg`, requests PCI regions, enables the device, maps BAR0, sets DMA mask, configures cache line size, allocates IRQ vectors, tests MSI/MSI-X, allocates driver memory, saves PCI state, inspects adapter interrupt/reset state, registers IRQs, optionally creates a reset workqueue, and links the adapter into `ipr_ioa_head`.
- `ipr_probe()` performs second-stage setup: calls `ipr_probe_ioa_part2()`, registers the SCSI host, creates trace/dump/sysfs files, enables scanning, initializes optional IRQ polling for secondary HRRQs, and starts SCSI scanning.
- `__ipr_remove()` performs adapter bringdown and resource removal, including reset synchronization, marking HRRQs as removing, initiating adapter shutdown/reset, flushing work, unlinking from the global adapter list, and freeing resources.
- `ipr_remove()` removes sysfs/debug files, unregisters the SCSI host, then delegates to `__ipr_remove()`.
- `ipr_shutdown()` handles system shutdown/reboot, disables IRQ polling when active, waits for reset reload completion, chooses normal vs quiesce shutdown for fast reboot on SIS64, initiates bringdown, and may free IRQs/disable PCI device.
- `ipr_pci_table[]` lists supported IBM/Mylex/Adaptec PCI device/subsystem IDs and per-device flags such as `IPR_USE_LONG_TRANSOP_TIMEOUT` and `IPR_USE_PCI_WARM_RESET`.
- `ipr_err_handler` wires PCI error recovery callbacks into the PCI core.
- `ipr_driver` registers probe/remove/shutdown/error handlers with the PCI subsystem.
- `ipr_halt()` is a reboot notifier that sends `IPR_IOA_SHUTDOWN` / `IPR_SHUTDOWN_PREPARE_FOR_NORMAL` to active adapters before restart/halt/poweroff, except some fast-reboot SIS64 cases.
- `ipr_init()` registers the reboot notifier and PCI driver; `ipr_exit()` unregisters both.

Key dependencies visible in this chunk:

- Linux PCI APIs: `pci_request_regions`, `pci_enable_device`, `pci_ioremap_bar`, `pci_alloc_irq_vectors`, `pci_irq_vector`, `pci_free_irq_vectors`, `pci_set_master`, `pci_save_state`, `pci_register_driver`.
- Linux IRQ APIs: `request_irq`, `free_irq`, `IRQF_SHARED`, `irq_poll_init`, `irq_poll_disable`.
- SCSI midlayer: `scsi_host_alloc`, `scsi_add_host`, `scsi_scan_host`, `scsi_remove_host`, `scsi_host_put`.
- Kernel synchronization: spinlocks, wait queues, workqueues, list operations, memory barrier `wmb()`.
- MMIO and DMA: `readl`, `writel`, `iounmap`, `dma_set_mask_and_coherent`.
- Sysfs/debug integration through trace, dump, and async error log files.

Integration role:

- This is the adapter-facing registration and lifecycle layer tying the driver into PCI hotplug, SCSI host registration, interrupt delivery, error recovery, system reboot notification, and shutdown semantics.
- The visible probe path prepares low-level PCI/MMIO/DMA/IRQ state before exposing the adapter to the SCSI subsystem.
- The remove/shutdown paths coordinate with reset state and workqueues to avoid tearing down resources while adapter reset/reload logic is active.

Risks and edge cases:

- Probe cleanup is complex and label-driven; ordering matters because resources are acquired incrementally across PCI regions, device enablement, BAR mapping, IRQ vectors, memory allocation, IRQ registration, and SCSI/sysfs registration.
- MSI/MSI-X support is not trusted solely from PCI capabilities; the driver actively tests delivery and falls back to legacy interrupts.
- Reset/error recovery is tightly interwoven with PCI channel state via `pci_channel_offline()` and `ipr_wait_for_pci_err_recovery()`.
- Removal waits for `in_reset_reload` and marks HRRQs as removing before bringdown, which suggests races with interrupt/completion paths are a central concern.
- Optional IRQ polling is enabled only for SIS64 with multiple vectors and must be disabled during shutdown.
- `ipr_halt()` issues shutdown-prepare commands under global and host locks; correctness depends on `allow_cmds`, free command availability, and callback return-to-free-list behavior.

Study notes:

- Follow `ipr_probe_ioa()` first when studying initialization; it shows the driver’s required hardware bringup order.
- Compare the failure labels in `ipr_probe_ioa()` with the successful remove path to verify resource symmetry.
- Trace how `hrrq_num`, `nvectors`, MSI/MSI-X state, and `iopoll_weight` interact; this chunk shows vector count limiting and secondary HRRQ polling setup.
- The PCI ID table is important configuration source: device flags directly affect timeout policy and reset method selection.
- For shutdown behavior, distinguish `ipr_halt()` reboot notifier shutdown-prepare from `ipr_shutdown()` PCI shutdown bringdown.
