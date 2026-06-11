# Research: sources/bpf-next/drivers/scsi/hpsa.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/scsi/hpsa.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/scsi/hpsa.c/chunk-ee4d54a5bdc1-00001-of-00002_research.md` |
| 2 | 262144-278976 | `Docs/researches/chunks/sources/bpf-next/drivers/scsi/hpsa.c/chunk-ee4d54a5bdc1-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-ee4d54a5bdc1-00001-of-00002`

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

### Chunk 2: `chunk-ee4d54a5bdc1-00002-of-00002`

## `sources/bpf-next/drivers/scsi/hpsa.c`

Purpose: this chunk covers late-stage HPSA controller setup/teardown for performant and I/O accelerator modes, SAS transport object management, SAS transport callbacks, PCI driver module registration, and compile-time ABI/layout checks for hardware-facing structs.

Important symbols/configuration:
- `hpsa_alloc_ioaccel1_cmd_and_bft()` / `hpsa_free_ioaccel1_cmd_and_bft()` allocate/free DMA-coherent ioaccel1 command blocks plus a block fetch table.
- `hpsa_alloc_ioaccel2_cmd_and_bft()` / `hpsa_free_ioaccel2_cmd_and_bft()` do the same for ioaccel2 and additionally manage SG chain blocks via `hpsa_allocate_ioaccel2_sg_chain_blocks()` / `hpsa_free_ioaccel2_sg_chain_blocks()`.
- `hpsa_put_ctlr_into_performant_mode()` checks `hpsa_simple_mode`, reads `TransportSupport`, allocates accelerator resources if supported, sets reply queues, allocates `blockFetchTable`, and calls `hpsa_enter_performant_mode()`.
- `hpsa_free_performant_mode()` releases block fetch table, reply queues, and ioaccel resources.
- `hpsa_drain_accel_commands()` scans `h->cmd_pool`, detects `CMD_IOACCEL1` / `CMD_IOACCEL2`, and sleeps until accelerated commands drain.
- SAS helpers allocate/free `hpsa_sas_node`, `hpsa_sas_port`, and `hpsa_sas_phy`, attach SAS phys/rphys, and link devices through `device->sas_port`.
- `hpsa_sas_transport_functions` provides the SAS transport callback table.
- `hpsa_init()` attaches SAS transport and registers `hpsa_pci_driver`; `hpsa_cleanup()` unregisters PCI and releases SAS transport.
- `verify_offsets()` uses `BUILD_BUG_ON(offsetof(...))` to enforce hardware ABI offsets for `raid_map_data`, `io_accel2_cmd`, and `io_accel1_cmd`.

Dependencies:
- Linux PCI, DMA, SCSI, and SAS transport APIs: `pci_register_driver`, `dma_alloc_coherent`, `sas_attach_transport`, `sas_port_alloc_num`, `sas_phy_alloc`, `sas_rphy_add`, etc.
- Kernel memory/list primitives: `kmalloc`, `kfree`, `kzalloc_obj`, `INIT_LIST_HEAD`, `list_add_tail`, `list_del`, `list_for_each_entry_safe`.
- MMIO/config access helpers/macros visible here: `readl`, `writel`, `CFGTBL_Trans_io_accel1`, `CFGTBL_Trans_io_accel2`, `PERFORMANT_MODE`.
- Driver-private state in `struct ctlr_info`, `struct CommandList`, `struct hpsa_scsi_dev_t`, and SAS wrapper structs.

Integration role:
- This code bridges controller capability discovery with runtime queue/accelerator allocation before performant mode is enabled.
- The SAS section exposes HPSA-managed devices to the kernel SAS transport layer, mapping controller/device SAS addresses into `sas_port`, `sas_phy`, and `sas_rphy` objects.
- Module entry/exit integrates the file with kernel driver probing through PCI registration and SAS transport registration.

Risks:
- Resource unwinding is complex: performant-mode setup allocates several independent DMA and heap objects, so cleanup labels must stay synchronized with allocation order.
- DMA command pool alignment is hardware-sensitive; the `BUILD_BUG_ON` alignment checks are critical.
- `hpsa_drain_accel_commands()` manipulates command refcounts while polling all commands; correctness depends on `cmd_free()` and refcount semantics defined elsewhere.
- Several SAS callbacks are stubs returning success or fixed errors, so management tooling may see limited SAS functionality.
- `verify_offsets()` indicates strict binary layout coupling to firmware/hardware; struct edits can silently break hardware ABI unless these checks are preserved.

Study notes:
- Start with `hpsa_put_ctlr_into_performant_mode()` to understand allocation order and fallback behavior.
- Compare ioaccel1 vs ioaccel2 allocation paths: ioaccel2 adds SG chain block management and has a different command alignment/struct layout.
- Trace SAS lifecycle through `hpsa_add_sas_host()`, `hpsa_add_sas_device()`, `hpsa_remove_sas_device()`, and `hpsa_delete_sas_host()`.
- Treat `verify_offsets()` as documentation of the device-facing wire format; it is as important as runtime logic for this driver chunk.
