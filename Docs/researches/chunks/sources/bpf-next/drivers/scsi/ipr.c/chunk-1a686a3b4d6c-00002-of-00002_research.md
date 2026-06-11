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
