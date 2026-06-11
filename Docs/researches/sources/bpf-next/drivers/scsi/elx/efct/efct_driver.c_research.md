# Research: sources/bpf-next/drivers/scsi/elx/efct/efct_driver.c

Source group: `group-003195-9e6c64c68e60`
Grouped report: `Docs/researches/groups/group-003195-9e6c64c68e60_research.md`

## `sources/bpf-next/drivers/scsi/elx/efct/efct_driver.c`
- Purpose: top-level PCI driver and device lifecycle manager for Broadcom/Emulex `efct` Fibre Channel target adapters.
- Driver-wide setup: `efct_device_init()` initializes target-server infrastructure and FC transport registration; `efct_init()` then registers the PCI driver. Shutdown reverses those steps.
- Important callbacks/template: `efct_libefc_templ` supplies mailbox, ELS/BLS send, nport/node, and sequence-free hooks into the `libefc` core.
- Device lifecycle: `efct_pci_probe()` enables the PCI function, sets MWI, claims BARs, allocates `struct efct`, maps MMIO bars, configures DMA mask, asks hardware how many interrupts it needs via `efct_device_interrupts_required()`, sets up MSI-X threads, then calls `efct_device_attach()`.
- Attach path: `efct_device_attach()` fills identification/logging defaults, allocates and initializes the transport (`efct_xport_*`), configures `libefc` in `efct_efclib_config()`, enables MSI-X IRQs, marks the device attached, and optionally starts firmware-update flow.
- Firmware path: `efct_request_firmware_update()` loads `<model>.grp`, compares current firmware revision against `struct efct_hw_grp_hdr`, streams the image through `efct_firmware_write()`, and may call `efct_fw_reset()` based on returned change status.
- Interrupts: threaded-only IRQ model using `request_threaded_irq(..., NULL, efct_intr_thread, IRQF_ONESHOT, ...)`; handler calls `efct_hw_process()` with a time budget.
- Error recovery: PCI AER hooks (`efct_pci_io_error_detected`, `efct_pci_io_slot_reset`, `efct_pci_io_resume`) detach/rebuild the device around channel errors and slot reset.
- Dependencies: internal `efct_hw`, `efct_xport`, `efct_scsi`, `efct_unsol`, `libefc`, Linux firmware loader, PCI/MSI-X/DMA APIs.
- Integration role: orchestrator between PCI/hardware, libefc protocol engine, and FC target-side SCSI transport.
- Risks: several detach/reattach paths are reused across normal probe/remove, firmware reset, and PCI AER; robustness depends on those being idempotent. BAR mapping simply walks MEM resources and packs them into `efct->reg[]`, so consumers must know that compacted indexing. Firmware update occurs during attach if `efct_req_fw_upgrade` is true, which may add probe-time latency and failure modes.
- Study notes: read in order `efct_pci_probe()`, `efct_device_attach()`, `efct_efclib_config()`, then the firmware and AER helpers; many subsystem details are delegated to other files not included here.
