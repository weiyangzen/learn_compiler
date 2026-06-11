# Research: sources/bpf-next/drivers/scsi/3w-9xxx.c

Source group: `group-003166-8967c550fee1`
Grouped report: `Docs/researches/groups/group-003166-8967c550fee1_research.md`

## `sources/bpf-next/drivers/scsi/3w-9xxx.c`
- Purpose: PCI/SCSI driver for 3ware 9000-series RAID controllers (`9000`, `9550SX`, `9650SE`, `9690SA`), handling probe/remove, DMA command submission, interrupt-driven completion, reset/recovery, AEN/event handling, and a userspace passthrough character device.
- Important symbols/config: `TW_DRIVER_VERSION`, module param `use_msi`, global `twa_device_extension_list[]`, char device major `twa_major`, sysfs host attribute `stats`, and `driver_template` with `can_queue = TW_Q_LENGTH - 2`, `sg_tablesize = TW_APACHE_MAX_SGL_LENGTH`, `max_sectors = TW_MAX_SECTORS`, and forced 60s request timeout via `twa_sdev_configure()`.
- Command path: `twa_scsi_queue_lck()` allocates a request ID, stores the `scsi_cmnd`, and calls `twa_scsiop_execute_scsi()`. `twa_post_command_packet()` either posts directly or moves work to the pending queue. `twa_interrupt()` drains command and response queues, fills sense data, reports residuals for single-SGL transfers, unmaps DMA if needed, and completes `scsi_done()`.
- AEN/control path: `twa_aen_read_queue()`, `twa_aen_complete()`, `twa_aen_drain_queue()`, and `twa_aen_queue_event()` implement firmware event draining and an in-memory circular event log. `twa_aen_sync_time()` writes controller scheduler time based on host local time.
- Userspace interface: `twa_chrdev_ioctl()` supports firmware passthrough plus compatibility/event/lock management via `TW_IOCTL_*`; passthrough uses coherent DMA and waits on `ioctl_wqueue`. This is the management-plane integration point beyond normal SCSI I/O.
- Dependencies: heavy use of Linux PCI, DMA, SCSI midlayer, sysfs, waitqueue, IRQ, and power-management APIs; firmware wire format and register semantics come from `3w-9xxx.h`.
- Risks: `twa_chrdev_open()` explicitly races with remove; character-device registration is global and `twa_remove()` unregisters it unconditionally even if other adapters remain; `twa_device_extension_list`/count management is index-based and not visibly compacted on remove; suspend/resume ordering around `pci_enable_msi()` vs `request_irq()` is asymmetrical and worth auditing; AEN timestamps use `u32` seconds and the code comments note year-2106 overflow.
- Study notes: the small-buffer optimization is in `twa_command_mapped()` and `twa_scsiop_execute_scsi_complete()`; compatibility negotiation is centered in `twa_check_srl()`/`twa_initconnection()`; reset recovery is `twa_reset_device_extension()` plus `twa_reset_sequence()`.
