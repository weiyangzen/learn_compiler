# Research: sources/bpf-next/drivers/scsi/3w-sas.c

Source group: `group-003166-8967c550fee1`
Grouped report: `Docs/researches/groups/group-003166-8967c550fee1_research.md`

## `sources/bpf-next/drivers/scsi/3w-sas.c`
- Purpose: PCI/SCSI driver for LSI 3ware 9750 SAS/SATA RAID controllers, using a newer inbound/outbound queue and sense-buffer model than `3w-9xxx`, while still exposing SCSI I/O, AEN handling, resets, power management, and a firmware passthrough char device.
- Important symbols/config: `TW_DRIVER_VERSION`, module param `use_msi`, sysfs binary files `3ware_aen_read` and `3ware_compat_info`, text attribute `3ware_stats`, char device major `twl_major`, and `driver_template` with `sg_tablesize = TW_LIBERATOR_MAX_SGL_LENGTH` and a forced 60s timeout.
- Command path: `twl_scsi_queue_lck()` assigns a request ID and `twl_scsiop_execute_scsi()` builds `TW_Command_Apache` packets with ISO SGL entries. `twl_post_command_packet()` writes the high/low inbound queue registers. `twl_interrupt()` consumes outbound MFAs, handles separate sense-buffer completions, and finishes SCSI or ioctl work.
- Reset/AEN path: `twl_reset_sequence()` performs soft reset polling, `twl_initconnection()`, preloads sense buffers into the outbound queue, then drains AENs with `twl_aen_drain_queue()`. `twl_handle_attention_interrupt()` reacts to doorbell bits and kicks AEN reads.
- Userspace/management role: `twl_chrdev_ioctl()` only implements `TW_IOCTL_FIRMWARE_PASS_THROUGH` and is noted as used by `smartmontools`; sysfs binary attributes expose raw event queue contents and compatibility info to privileged users.
- Dependencies: Linux PCI/SCSI/DMA/sysfs/IRQ APIs plus binary controller definitions from `3w-sas.h`; uses `sys_tz` and `ktime_get_real_seconds()` for event timing and controller time sync.
- Risks: same global char-device lifecycle issue as `3w-9xxx` (`unregister_chrdev()` on remove regardless of remaining adapters); `twl_device_extension_list` is count/index based with no visible compaction; resume again requests IRQ before re-enabling MSI; raw sysfs binary exports depend on exact in-memory struct layout; sense/error handling is harder to reason about because failures may arrive as separate sense-buffer MFAs instead of normal command completions.
- Study notes: compared with `3w-9xxx`, the big architectural shift is queue transport: register pairs (`HIBQ*`/`HOBQ*`) and reusable sense-buffer MFAs replace the older response-queue/status-bit flow.
