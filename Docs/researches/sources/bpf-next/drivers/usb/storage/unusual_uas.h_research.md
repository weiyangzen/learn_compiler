# Research: sources/bpf-next/drivers/usb/storage/unusual_uas.h

Source group: `group-003460-e914d0c39e46`
Grouped report: `Docs/researches/groups/group-003460-e914d0c39e46_research.md`

## `sources/bpf-next/drivers/usb/storage/unusual_uas.h`
- Purpose: unusual-device table specific to the UAS driver.
- Important entries: mostly quirk flags like `US_FL_IGNORE_UAS`, `US_FL_NO_REPORT_OPCODES`, `US_FL_NO_ATA_1X`, `US_FL_BROKEN_FUA`, `US_FL_ALWAYS_SYNC`, `US_FL_NO_REPORT_LUNS`.
- Dependencies: included by `uas.c` and also conditionally from `unusual_devs.h`; requires includer-defined `UNUSUAL_DEV`.
- Integration role: contributes UAS USB ID matches and carries UAS-specific device policy, especially when hardware must fall back to BOT or restrict certain SCSI features.
- Risks: `US_FL_IGNORE_UAS` directly changes which kernel driver binds; this file materially decides transport architecture for matching devices.
- Study notes: some devices appear in both BOT and UAS tables with different quirks, reflecting transport-specific failure modes.
