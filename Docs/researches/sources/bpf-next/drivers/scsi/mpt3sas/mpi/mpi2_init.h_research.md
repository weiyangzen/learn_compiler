# Research: sources/bpf-next/drivers/scsi/mpt3sas/mpi/mpi2_init.h

Source group: `group-003240-e90f9eb9bccd`
Grouped report: `Docs/researches/groups/group-003240-e90f9eb9bccd_research.md`

## `sources/bpf-next/drivers/scsi/mpt3sas/mpi/mpi2_init.h`

Defines initiator-mode message ABIs for runtime SCSI operations: SCSI I/O requests/replies, task management requests/replies, and SCSI enclosure processor (SEP) requests/replies. This is the execution-path counterpart to the config schemas.

Important symbols and configuration:
- `MPI2_SCSI_IO_REQUEST` and `MPI25_SCSI_IO_REQUEST` are the main I/O submission formats for MPI2.0 vs MPI2.5/2.6. They include target handle, sense buffer address, SGL layout, LUN, control flags, and optional EEDP/DIF metadata.
- `MPI2_SCSI_IO_CDB_UNION` and `MPI25_SCSI_IO_CDB_UNION` allow either inline CDBs, EEDP-enhanced layouts, or SGE-based large-CDB indirection.
- Control/flag macros are dense and important:
  - `MPI2_SCSIIO_CONTROL_*` covers data direction, task/command priority, queue attribute, and TLR.
  - `MPI2_SCSIIO_EEDPFLAGS_*` and `MPI25_SCSIIO_EEDPFLAGS_*` define protection-information behavior.
  - `MPI25_SCSIIO_DMAFLAGS_*` encode how four SGL slots are interpreted for data/cache DIF/interleaved/host DIF flows.
- `MPI2_SCSI_IO_REPLY` returns transport/SCSI completion state plus transfer counts, response info, and MPI2.5+ EEDP observation fields.
- `MPI2_SCSI_TASK_MANAGE_REQUEST` / `REPLY` expose abort/reset/query task-management operations; `MPI2_SEP_REQUEST` / `REPLY` expose enclosure slot LED/status control.

Dependencies and integration role:
- Depends on common MPI base definitions for integer types, LUN encoding macros, SGE unions (`MPI2_SGE_*`, `MPI25_SGE_*`, `MPI2_IEEE_SGE_SIMPLE64`), and likely endianness annotations from kernel headers (`__be32` in `MPI2_SCSI_IO_CDB_EEDP32`).
- These messages are on the fast path between the Linux driver and controller firmware, so field semantics directly affect DMA, queueing, DIF/EEDP, and error handling.

Risks:
- This header is highly ABI-sensitive: offsets, union choices, and generation-specific request variants must match the controller exactly.
- MPI2.0 and MPI2.5 requests are similar but not identical; notable differences include `SGLFlags` vs `DMAFlags`, `EEDPBlockSize` width, and CDB/SGL union types. Mixing them would silently break request formatting.
- `MPI2_SCSI_IO_REPLY` reuses reserved MPI2.0 space for MPI2.5+ EEDP fields; consumers need generation awareness when interpreting trailing members.
- `__be32 PrimaryReferenceTag` is the clearest endianness-sensitive field in the file; callers need to preserve the required byte order.

Study notes:
- Study request/reply pairs together and map each control macro to its exact field.
- The most important split is between classic SCSI I/O, task management, and SEP control; they are separate firmware functions sharing similar MPI message framing.
- For protection-information work, trace the interaction among `EEDPFlags`, EEDP tag fields, DMA flags, and reply observation fields.
