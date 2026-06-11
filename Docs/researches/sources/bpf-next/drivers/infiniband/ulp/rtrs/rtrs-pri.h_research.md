# Research: sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-pri.h

Source group: `group-002013-31c39138ddd3`
Grouped report: `Docs/researches/groups/group-002013-31c39138ddd3_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-pri.h`
- Purpose: internal RTRS protocol and transport ABI for both client and server.
- Important symbols/config:
  protocol version macros, immediate-data bit layout (`MAX_IMM_*`, `rtrs_to_imm()`, `rtrs_to_io_rsp_imm()`), common constants (`SERVICE_CON_QUEUE_DEPTH`, `MAX_PATHS_NUM`, heartbeat timings, `RTRS_MAGIC`), and all wire structs (`rtrs_msg_conn_req/rsp`, `info_req/rsp`, `rkey_rsp`, `rdma_read/write`).
- Shared transport objects:
  `struct rtrs_ib_dev`, `rtrs_rdma_dev_pd`, `rtrs_con`, `rtrs_path`, `rtrs_iu`; plus prototypes for CQ/QP, IU, heartbeat, and PD-pool helpers implemented in `rtrs.c`.
- Integration role:
  this is the real internal contract for client/server interoperability and shared RDMA infrastructure.
- Risks:
  immediate-data packing is size-constrained and central to correctness; both client and server validate queue-depth/chunk-size against `MAX_IMM_PAYL_BITS`. Wire struct field sizes and endian conversions are ABI-critical.
- Study notes:
  start here before reading client/server logic. The helper macros at the bottom (`STAT_ATTR`) also explain how sysfs stats files are generated.
