# Research: sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs.h

Source group: `group-002013-31c39138ddd3`
Grouped report: `Docs/researches/groups/group-002013-31c39138ddd3_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs.h`
- Purpose: public RTRS API exposed to upper layers/users inside the kernel tree.
- Important symbols:
  client API types/functions (`rtrs_clt_ops`, `rtrs_clt_req_ops`, `rtrs_clt_open/close/request/query/get_permit/put_permit/rdma_cq_direct`);
  server API types/functions (`rtrs_srv_ops`, `rtrs_srv_open/close/resp_rdma/set_sess_priv/get_path_name/get_queue_depth`);
  shared address helpers and `struct rtrs_addr`.
- Integration role:
  boundary between transport implementation and higher-level consumers. It intentionally hides client/server private structs.
- Dependencies:
  basic socket/scatterlist kernel headers only; private internals stay out of this header.
- Risks:
  callback semantics are subtle: server `rdma_ev()` may defer completion and later call `rtrs_srv_resp_rdma()`, while client completion is asynchronous through `conf_fn`.
- Study notes:
  read this first if you want the external contract, then map each exported symbol back to `rtrs-clt.c`, `rtrs-srv.c`, or `rtrs.c`.
