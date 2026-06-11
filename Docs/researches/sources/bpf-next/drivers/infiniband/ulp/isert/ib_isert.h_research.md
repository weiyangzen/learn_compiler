# Research: sources/bpf-next/drivers/infiniband/ulp/isert/ib_isert.h

Source group: `group-002012-97872f553aae`
Grouped report: `Docs/researches/groups/group-002012-97872f553aae_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/isert/ib_isert.h`
- Purpose: private header for the iSER target, defining constants, descriptor structs, inline buffer-layout helpers, connection/device/NP structures, and command-private state.
- Important symbols/configuration: queue/size macros `ISER_HEADERS_LEN`, `ISER_RX_PAYLOAD_SIZE`, `ISERT_QP_MAX_REQ_DTOS`, `ISER_RX_SIZE`, SG table bounds; enums `isert_desc_type`, `iser_conn_state`; structs `iser_rx_desc`, `iser_tx_desc`, `isert_cmd`, `isert_conn`, `isert_device`, `isert_np`.
- Dependencies: RDMA CM/verbs, `rdma/rw.h`, and `scsi/iser.h`. Inline helpers like `isert_get_iser_hdr()` and `isert_get_data()` encode the receive-buffer alignment contract.
- Integration role: supports `ib_isert.c` by storing per-command RDMA context (`rdma_rw_ctx`), TX descriptor, and login/RX ring metadata. `send_wr` is embedded in `iser_tx_desc`, enabling direct chaining or send-with-invalidate decisions later.
- Risks and study notes: receive buffer layout depends on 512-byte alignment (`PTR_ALIGN(..., 512)` and `WARN_ON((uintptr_t)data & 511)`), so any change to `ISER_RX_SIZE` or header packing would need careful review.
