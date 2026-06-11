# Research: sources/bpf-next/include/scsi/scsi_devinfo.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/scsi_devinfo.h`
Purpose: bitmask definitions for SCSI device blacklist/quirk handling. Important symbols are `BLIST_*` flags, `__BLIST_LAST_USED`, and masks for unused/high-unused bits. Dependencies are only `blist_flags_t` from `scsi_device.h`. Integration role: these flags feed device initialization/configuration policy, often mirrored into `struct scsi_device` capability bits. Risks/study notes: comments mark deprecated and unused slots; flags are ABI-like internal contracts between quirk tables and core behavior, so bit positions matter.
