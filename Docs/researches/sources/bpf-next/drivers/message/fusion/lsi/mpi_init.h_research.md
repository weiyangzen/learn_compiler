# Research: sources/bpf-next/drivers/message/fusion/lsi/mpi_init.h

Source group: `group-002279-0de8bc909146`
Grouped report: `Docs/researches/groups/group-002279-0de8bc909146_research.md`

## `sources/bpf-next/drivers/message/fusion/lsi/mpi_init.h`
Purpose: initiator-mode I/O/control ABI header. It defines SCSI I/O requests/replies, extended “SCSI IO 32” requests with EEDP and alternate addressing, SCSI task management messages, and SCSI enclosure processor (SEP) control messages.

Important symbols/configuration:
- Basic I/O: `MSG_SCSI_IO_REQUEST` / `MSG_SCSI_IO_REPLY`.
- Control/data semantics are encoded through `MPI_SCSIIO_CONTROL_*` and `MPI_SCSIIO_MSGFLGS_*`: direction, extra CDB length, task attribute, task-management overlay bits, sense buffer placement/width.
- Reply interpretation relies on `MPI_SCSI_STATUS_*`, `MPI_SCSI_STATE_*`, and `MPI_SCSI_RSP_INFO_*`.
- Extended I/O: `MSG_SCSI_IO32_REQUEST` / `MSG_SCSIIO32_IO_REPLY` add port-based addressing, 32-byte CDB support, bidirectional lengths, EEDP tags/masks/block size, alternate device addressing (`SCSIID` vs `WWID`), and SGL offsets.
- Task management: `MSG_SCSI_TASK_MGMT` / `_REPLY` with `MPI_SCSITASKMGMT_TASKTYPE_*`, response codes, and msgflag options such as `DO_NOT_SEND_TASK_IU` and reset behavior selectors.
- SEP control: `MSG_SEP_REQUEST` / `_REPLY` manage slot LEDs/status/fault semantics with a large slot-status bitfield set and alternate enclosure-slot vs bus/target addressing.

Dependencies:
- Uses shared MPI types/macros and `SGE_IO_UNION` / `SGE_SIMPLE_UNION`.
- Assumes `Function`, `MsgContext`, `IOCStatus`, and bus/target/LUN conventions are defined consistently across the larger MPI stack.

Integration role:
- This is the active data-plane header for initiator-mode firmware commands: normal SCSI reads/writes, error/sense handling, task abort/reset flows, and enclosure sideband control.
- `MSG_SCSI_IO32_REQUEST` is the most feature-rich path and likely the bridge to protection-information capable devices.

Risks:
- `Control` fields overload many behaviors into masks/shifts; mixing task-management bits with data-direction or CDB length would produce malformed firmware requests.
- LUN fields are raw 8-byte arrays plus helper masks, so higher-level code must serialize hierarchical LUN addressing correctly.
- SCSI IO32 is easy to misuse: `Flags`, `MsgFlags`, EEDP fields, bidirectional lengths, and SGLOffset bytes all interact, and the unioned CDB/SGE area changes meaning based on flags.
- SEP slot status uses separate request vs reply bit names with overlapping values; treating them as identical semantics would be sloppy.

Study notes:
- For ordinary initiator flows, focus first on `MSG_SCSI_IO_REQUEST/REPLY` and their control/status macros.
- Study `MSG_SCSI_IO32_REQUEST` separately as a newer ABI tier with substantially different addressing and data-protection support.
- Task management and SEP messages are control-plane adjuncts; they share the same MPI message framing style but target very different firmware subsystems.
