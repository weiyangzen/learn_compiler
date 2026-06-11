## `sources/bpf-next/drivers/scsi/hpsa.c`

Partial view of the Linux `hpsa` SCSI driver for HP/Microchip Smart Array SAS/RAID controllers. It registers a PCI-backed SCSI host driver, manages controller discovery/reset, exposes logical and physical devices to the SCSI/SAS layers, supports cciss-compatible ioctls, and implements normal CISS plus HP SSD Smart Path I/O acceleration paths.

Important configuration and symbols:
- Driver identity: `HPSA_DRIVER_VERSION`, `DRIVER_NAME`, module metadata, `MODULE_ALIAS("cciss")`.
- Runtime module parameter: `hpsa_simple_mode`, forcing simple transport instead of performant mode.
- Hardware matching: `hpsa_pci_device_id[]` and `products[]` map PCI/subsystem IDs to controller names and access methods.
- SCSI integration: `hpsa_driver_template` wires `queuecommand`, scan hooks, device reset EH, ioctl handlers, device lifecycle hooks, and sysfs groups.
- Sysfs attributes expose controller/device state such as RAID level, LUN ID, SAS address, Smart Path status, outstanding commands, transport mode, reset capability, controller number, and legacy-board status.
- Command management centers on `struct CommandList`, `cmd_alloc()`, `cmd_free()`, `cmd_tagged_alloc()`, `cmd_tagged_free()`, DMA-backed command/error pools, and block-layer request tags offset by `HPSA_NRESERVED_CMDS`.

Major implementation areas visible:
- Device discovery scans physical and logical LUNs using REPORT PHYS/LOG, inquiry/VPD pages, BMIC commands, and then reconciles `h->dev[]` via `adjust_hpsa_scsi_table()`.
- Logical volumes and physical disks are distinguished by SCSI-3 LUN address mode. Physical devices may be exposed through the SAS transport path; logical RAID volumes through the SCSI midlayer.
- RAID offload support loads RAID maps, maps logical I/O to physical disks for eligible reads/writes, handles RAID 0/1/ADM/5/6 cases, and falls back to normal CISS when ineligible.
- I/O acceleration supports `CMD_IOACCEL1` and `CMD_IOACCEL2`, with separate command formats, SG handling, reply queues, error decoding, retry-to-RAID-path behavior, and encryption tweak setup.
- Normal I/O path is `hpsa_scsi_queue_command()` -> optional `hpsa_ioaccel_submit()` -> `hpsa_ciss_submit()` -> interrupt completion -> `complete_scsi_command()`.
- Reset/error handling includes SCSI device reset, controller soft/hard reset paths for kdump/reset-devices, lockup heartbeat detection, command failure on controller lockup, and device readiness polling with TEST UNIT READY.
- User ABI surface includes cciss ioctl compatibility: `CCISS_GETPCIINFO`, `CCISS_GETDRIVVER`, `CCISS_PASSTHRU`, `CCISS_BIG_PASSTHRU`, plus 32-bit compat translations.
- PCI/controller setup maps BARs/config tables, chooses interrupt mode, allocates IRQs, command pools, SG chain blocks, reply queues, enters simple then performant mode, and starts monitor/rescan/event workqueues.
- Removal/shutdown drains monitoring work, removes SAS/SCSI hosts, flushes cache, disables interrupts, frees DMA pools and mapped tables.

Dependencies:
- Linux kernel PCI, DMA, SCSI midlayer, SAS transport, blk-mq tags, workqueues, sysfs attributes, spinlocks/mutexes/atomics, completions, percpu state, and user-copy APIs.
- Local driver headers `hpsa_cmd.h` and `hpsa.h` provide controller structs, CISS/BMIC constants, command formats, access-method callbacks, RAID map layouts, and device limits.

Risks and sharp edges:
- Very concurrency-sensitive: device arrays, command refcounts, reset state, scan state, and lockup state are protected by several different locks and atomics.
- DMA mapping/unmapping paths differ across normal, ioctl, chained SG, ioaccel1, and ioaccel2 paths; mismatches would be high impact.
- Several paths intentionally retry or fall back from accelerated I/O to normal CISS; subtle status handling changes could affect data path correctness.
- User passthrough ioctls require `CAP_SYS_RAWIO` but still marshal arbitrary command buffers into DMA commands, so copy bounds and SG sizing are ABI-critical.
- Visible oddity: `hpsa_disable_rld_caching()` checks `if (unlikely(h->lockup_detected)) return;`, which tests the percpu pointer rather than `lockup_detected(h)`.
- Visible oddity: `hpsa_kdump_hard_reset_controller()` later calls `controller_reset_failed(vaddr)` although the helper expects a config-table pointer.
- The chunk ends mid-`hpsa_enter_performant_mode()`, so performant-mode setup is incomplete in this view.

Study notes:
- Start with `hpsa_init_one()` for lifecycle, then follow `hpsa_pci_init()`, `hpsa_scsi_host_alloc()`, `hpsa_put_ctlr_into_performant_mode()`, and `hpsa_scsi_add_host()`.
- For I/O flow, trace `hpsa_scsi_queue_command()`, `hpsa_ioaccel_submit()`, `hpsa_ciss_submit()`, interrupt handlers, and `complete_scsi_command()`.
- For discovery, trace `hpsa_scan_start()` -> `hpsa_update_scsi_devices()` -> `adjust_hpsa_scsi_table()`.
- For ABI/binary-tooling research, focus on ioctl structs, DMA command layouts, tag encoding via `DIRECT_LOOKUP_SHIFT`, SG chain descriptors, config-table MMIO layout, and PCI ID tables.
