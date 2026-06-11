# Research: sources/bpf-next/include/linux/usb/uas.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/usb/uas.h`
Purpose: protocol layout definitions for USB Attached SCSI. Important symbols: packed IU structs (`iu`, `command_iu`, `task_mgmt_iu`, `sense_iu`, `response_iu`), IU IDs, task-management function codes, response codes, pipe IDs/tag types. Dependencies: SCSI core types and sense buffer sizing. Integration role: wire-format contract for UAS host/device drivers. Risks: all structs are packed and protocol-sized; endian annotations matter; `cdb[16]` comment flags false positives from bounds tools, so callers must still validate actual CDB usage. Study notes: `sense_iu` header is intentionally reused for read/write ready IUs.
