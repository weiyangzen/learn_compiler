# Research: sources/bpf-next/include/scsi/scsi_driver.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/scsi_driver.h`
Purpose: upper-level SCSI driver registration interface layered on generic device-driver infrastructure. Important symbols are `struct scsi_driver`, registration/unregistration helpers, interface registration, and `scsi_cmd_to_driver()`. Dependencies are device core, block status types, and `scsi_cmnd.h`. Integration role: ULDs like disk/tape/cd drivers implement this contract for probe/remove/resume, command init/uninit, completion, and EH hooks. Risks/study notes: `scsi_cmd_to_driver()` explicitly must not be used for passthrough commands because it assumes a bound `sdev_gendev.driver`.
