# Research: sources/bpf-next/drivers/message/fusion/lsi/mpi_lan.h

Source group: `group-002280-82b6118864cc`
Grouped report: `Docs/researches/groups/group-002280-82b6118864cc_research.md`

## `sources/bpf-next/drivers/message/fusion/lsi/mpi_lan.h`
- Purpose: defines MPI LAN send/receive/reset request/reply messages plus reply-context bitfield helpers for LAN-capable IOC firmware.
- Important symbols: `MSG_LAN_SEND_REQUEST/REPLY`, `MSG_LAN_RECEIVE_POST_REQUEST/REPLY`, `MSG_LAN_RESET_REQUEST/REPLY`, and the `GET_/SET_` macros for packet length, bucket context, buffer context, and reply form.
- Dependencies: uses `U8/U16/U32`, `MPI_POINTER`, and `SGE_MPI_UNION`; assumes MPI function/opcode definitions exist elsewhere.
- Integration role: this is a specialized transport-side extension of the generic MPI message framework. `BufferContext` and `BucketContext` values are meant to round-trip through firmware replies so the driver can recover posted receive buffers.
- Risks: `SG_List[1]` and `BucketContext[1]` are classic variable-length tails, so allocation/sizing must be manual. The reply-context macros mutate packed integers directly; callers must avoid sign/width mistakes and preserve unrelated bits.
- Study notes: `LAN_REPLY_FORM_*` is the main discriminator for how a context word should be decoded. The file is small and mostly ABI definitions rather than logic.
