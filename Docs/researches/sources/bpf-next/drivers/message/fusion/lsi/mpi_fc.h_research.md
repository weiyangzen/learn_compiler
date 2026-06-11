# Research: sources/bpf-next/drivers/message/fusion/lsi/mpi_fc.h

Source group: `group-002279-0de8bc909146`
Grouped report: `Docs/researches/groups/group-002279-0de8bc909146_research.md`

## `sources/bpf-next/drivers/message/fusion/lsi/mpi_fc.h`
Purpose: Fibre Channel direct-access message ABI header. It defines FC-side request/reply formats for link-service buffer posting, link-service responses, extended link-service sends, FC aborts, common transport sends, and primitive sends.

Important symbols/configuration:
- Receive path: `MSG_LINK_SERVICE_BUFFER_POST_REQUEST` posts buffers via `SGE_TRANS_SIMPLE_UNION`; `MSG_LINK_SERVICE_BUFFER_POST_REPLY` returns FC frame metadata (`Rctl_Did`, `Csctl_Sid`, `Type_Fctl`, sequence/exchange IDs, `WWNFORMAT`).
- Transmit/response path: `MSG_LINK_SERVICE_RSP_REQUEST/REPLY`, `MSG_EXLINK_SERVICE_SEND_REQUEST/REPLY`, `MSG_FC_COMMON_TRANSPORT_SEND_REQUEST/REPLY`, `MSG_FC_PRIMITIVE_SEND_REQUEST/REPLY`.
- Abort path: `MSG_FC_ABORT_REQUEST/REPLY` with `FC_ABORT_TYPE_*` selecting whether to cancel buffers or outstanding send requests.
- Bitfield helpers unpack composite FC header words: `MPI_FC_DID_*`, `MPI_FC_RCTL_*`, `MPI_FC_SID_*`, `MPI_FC_FCTL_*`, `MPI_FC_TYPE_*`.
- Legacy compatibility is preserved with obsolete aliases like `FCP_TARGET_*`, suggesting older consumers may still compile against this header.

Dependencies:
- Depends on shared MPI scalar types, `MPI_POINTER`, and SGE types (`SGE_SIMPLE_UNION`, `SGE_TRANS_SIMPLE_UNION`).
- Assumes generic MPI message header conventions (`Function`, `MsgFlags`, `MsgContext`, `IOCStatus`, `IOCLogInfo`) defined elsewhere in the messaging stack.

Integration role:
- Sits beside the generic MPI transport as the FC-specialized command set for firmware interactions that are more frame-oriented than ordinary SCSI initiator I/O.
- Complements `mpi_cnfg.h` FC config pages: config headers describe FC port/device state, while this file defines active FC message traffic and control operations.

Risks:
- Several request words multiplex message flags with FC addressing (`MsgFlags_Did`), so incorrect masking/shifting will silently target the wrong destination or corrupt flags.
- Old and new symbol names coexist; maintenance code can accidentally mix obsolete aliases with current ones.
- Wire-layout correctness is critical because these structures encode exchange identifiers, sequence counts, and FC header fragments directly.

Study notes:
- Read this as an FC message vocabulary, not a full FC protocol implementation.
- The most reusable decoding helpers are the DID/SID/RCTL/FCTL/TYPE masks and the abort/send flag definitions.
- `AliasIndex` support appears on send paths, tying this header back to FC alias configuration pages in `mpi_cnfg.h`.
