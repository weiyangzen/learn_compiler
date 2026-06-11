# Research: sources/bpf-next/include/scsi/scsi_ioctl.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/scsi_ioctl.h`
Purpose: legacy and internal SCSI ioctl definitions and kernel-side helper prototypes. Important symbols are ioctl numbers such as `SCSI_IOCTL_SEND_COMMAND`, door lock values, `Scsi_Ioctl_Command`, `Scsi_Idlun`, `Scsi_FCTargAddress`, and helpers for SG IO header copyin/copyout and command allowlisting. Dependencies are only present for kernel builds beyond the numeric ABI. Integration role: bridges block/scsi ioctls and userspace passthrough/administrative commands. Risks/study notes: ioctl numeric values are user ABI; `Scsi_FCTargAddress.host_wwn` comment notes inclusion of a null terminator despite fixed array size, worth checking in callers.
