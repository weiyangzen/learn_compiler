# Research: sources/bpf-next/drivers/scsi/bnx2i/57xx_iscsi_hsi.h

Source group: `group-003190-b35870a775de`
Grouped report: `Docs/researches/groups/group-003190-b35870a775de_research.md`

## `sources/bpf-next/drivers/scsi/bnx2i/57xx_iscsi_hsi.h`
Purpose: packed HSI structure definitions for iSCSI offload requests, responses, KCQEs, KWQEs, BDs, and queue doorbell-related records.

Important symbols/configuration: `struct iscsi_bd`, request/response structs for login/logout/text/TMF/SCSI/NOP/cleanup, `union iscsi_request`, `union iscsi_response`, `struct iscsi_kcqe`, `struct iscsi_kwqe_*`, and many bitfield mask/shift macros embedded beside fields.

Dependencies: endian-conditional layout via `__BIG_ENDIAN`/`__LITTLE_ENDIAN`, protocol constants from `57xx_iscsi_constants.h`, Linux fixed-width integer types.

Integration role: this is the binary contract between driver and firmware. Driver code in `bnx2i_hwi.c` writes these structures directly into DMA queues and interprets CQE memory by casting queue entries to these types.

Risks: layout correctness is critical. The code depends on exact field order, endian branches, and inline mask/shift definitions. Any compiler/layout mismatch or misuse of CPU endianness conversions would corrupt on-wire/on-firmware semantics.

Study notes: treat this as ABI documentation, not ordinary C modeling. Focus on which structs are SQ WQEs, which are CQEs, and which fields are host-endian vs firmware-defined raw values.
