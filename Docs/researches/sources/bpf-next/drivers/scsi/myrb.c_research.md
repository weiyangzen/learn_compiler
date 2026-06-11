# Research: sources/bpf-next/drivers/scsi/myrb.c

Source group: `group-003246-f7d2ddc58b43`
Grouped report: `Docs/researches/groups/group-003246-f7d2ddc58b43_research.md`

## `sources/bpf-next/drivers/scsi/myrb.c`
- Purpose: block/SCSI driver for Mylex DAC960/AcceleRAID/eXtremeRAID controllers. It supports several hardware families, exposes logical RAID volumes and physical devices, polls controller health, and integrates with Linux RAID class attributes.
- Important symbols:
  - Controller lifecycle: `myrb_detect`, `myrb_probe`, `myrb_cleanup`, `myrb_remove`.
  - Command execution core: `myrb_qcmd`, `myrb_exec_cmd`, `myrb_exec_type3`, `myrb_exec_type3D`.
  - Monitoring/control: `myrb_monitor`, `myrb_hba_enquiry`, `myrb_get_ldev_info`, `myrb_get_rbld_progress`, `myrb_bgi_control`, `myrb_get_event`.
  - SCSI frontends:
    - Logical drives: `myrb_ldev_queuecommand` emulates several commands locally and submits controller read/write commands.
    - Physical passthrough: `myrb_pthru_queuecommand` packages DCDB commands.
  - Sysfs/RAID integration: `raid_state`, `raid_level`, `rebuild`, `consistency_check`, host attrs, and `myrb_raid_functions`.
  - Hardware-specific backends: LA/PG/PD/P families each provide mailbox/IRQ/reset logic; old P controllers also translate command formats.
- Dependencies:
  - Uses PCI/MMIO or I/O ports depending on controller family, coherent DMA pools for SG/DCDB/mailboxes, SCSI host and raid class APIs.
  - Depends heavily on types/macros in `myrb.h` for mailbox formats, statuses, enquiry/config structures, and register offsets.
- Integration role: `myrb.c` is both common logic and per-family backend. It discovers controller capabilities, builds the SCSI-visible topology, translates controller status into SCSI/RAID-class state, and routes commands through mailbox interfaces.
- Risks:
  - Mixed transport models: some controllers use memory mailboxes, some only hardware mailboxes, some require opcode/data translation; bugs can be family-specific.
  - Queue/completion IDs reserve `0..2` for internal commands and use request tags offset by `+3`; this convention is easy to break.
  - The monitor workqueue drives state refresh and event draining asynchronously; stale cached state in `sdev->hostdata` is possible between refreshes.
  - Several paths emulate SCSI commands in software for logical volumes; correctness depends on cached `ldev_info` and controller-reported geometry/block size.
  - Old-controller translation helpers (`myrb_translate_*`) mutate mailbox payloads in place; these are subtle ABI shims worth extra attention.
- Study notes:
  - Read common command path first (`myrb_exec_cmd`, `myrb_handle_scsi`, `myrb_monitor`), then compare LA/PG/PD/P backend differences.
  - For user-visible behavior, trace `myrb_hba_enquiry` -> flags such as `need_ldev_info`/`need_rbld` -> `myrb_monitor`.
