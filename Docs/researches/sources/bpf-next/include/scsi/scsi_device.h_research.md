# Research: sources/bpf-next/include/scsi/scsi_device.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/scsi_device.h`
Purpose: definition of `struct scsi_device`, `struct scsi_target`, device states/events, VPD storage, command execution helpers, and device iteration/manipulation APIs. Important symbols include large flag sets inside `scsi_device`, event/VPD structs, `scsi_execute_cmd()` and retry/failure matching structs, target/device lookup/iteration helpers, online/block/created predicates, and many inquiry-derived capability accessors. Dependencies span workqueues, blk-mq, bitmaps, `scsi.h`, and host/transport object relationships. Integration role: main per-device/per-target state container linking the SCSI core, transports, LLDDs, sysfs, and internal command execution. Risks/study notes: many one-bit policy flags are sourced from blacklist and inquiry behavior; VPD pointers are RCU-protected; several APIs have distinct locking/refcount expectations (`shost_for_each_device` vs `__shost_for_each_device`); `sdev_data[]` is transport extension storage.
