# Research: sources/bpf-next/drivers/scsi/qedi/qedi_iscsi.h

Source group: `group-003256-f5123d751297`
Grouped report: `Docs/researches/groups/group-003256-f5123d751297_research.md`

## `sources/bpf-next/drivers/scsi/qedi/qedi_iscsi.h`
- Purpose: local protocol/header contract for the `qedi` iSCSI driver. It defines endpoint states, transport constants, and the main per-endpoint/per-connection/per-command structures shared across implementation files.
- Important symbols:
  - Transport defaults: keepalive, MTU/MSS, header lengths, and queue minimums such as `QEDI_SQ_WQES_MIN`.
  - Endpoint state values `EP_STATE_*`, including offload, disconnect, TCP FIN/RST, and failure states.
  - `struct qedi_endpoint`: firmware/offload-facing endpoint state, send queue DMA, doorbell info, and deferred offload work.
  - `struct generic_pdu_resc`: coherent DMA buffers and BD tables for login/logout/text/NOP traffic.
  - `struct qedi_conn`: class/iSCSI connection wrapper plus active command list, cleanup flags, firmware CID, and TMF synchronization state.
  - `struct qedi_cmd`: per-task state including header, S/G mapping, firmware task ID, slowpath/TMF fields, and CQE work embedding.
  - `QEDI_OFLD_WAIT_STATE()` encapsulates the endpoint offload wait condition.
- Dependencies/integration:
  - Pulls in `qedi.h` and Linux socket/completion primitives.
  - Structure layout is consumed directly by `qedi_iscsi.c` and `qedi_main.c`; fields like `offload_work`, `sq_pbl_dma`, `fw_cleanup_works`, and `sense_buffer_dma` are operational, not just metadata.
- Risks:
  - `state` is an `int` populated with bit-pattern constants, but call sites often compare for exact equality rather than testing bits.
  - Many fields are cross-thread/shared-state (`active_cmd_count`, `ep_disconnect_starting`, queue indices) and rely on external locking discipline not expressed in the header itself.
- Study notes:
  - This header is the best map of driver object ownership: endpoint for transport/offload, connection for session binding/recovery, command for task/CQE lifetime.
  - The `qedi_set_itt`/`qedi_get_itt` macros show that firmware ITT encoding is driver-defined rather than a plain passthrough.
