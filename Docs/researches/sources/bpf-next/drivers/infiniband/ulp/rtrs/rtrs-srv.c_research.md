# Research: sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-srv.c

Source group: `group-002013-31c39138ddd3`
Grouped report: `Docs/researches/groups/group-002013-31c39138ddd3_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-srv.c`
- Purpose: RTRS server transport implementation. It accepts RDMA CM connections, allocates per-session backing buffers/MRs, decodes client requests, dispatches callbacks to upper layers, returns IMM/RDMA responses, manages heartbeat, sysfs visibility, and teardown.
- Important symbols:
  exported API `rtrs_srv_open()/close()/resp_rdma()/set_sess_priv()/get_path_name()/get_queue_depth()`;
  connection/session management `rtrs_rdma_connect()`, `create_con()`, `get_or_create_srv()`, `close_path()`;
  IO flow `process_read()`, `process_write()`, `rtrs_srv_resp_rdma()`, `send_io_resp_imm()`, `rdma_write_sg()`;
  buffer setup `map_cont_bufs()` and inflight tracking via `percpu_ref`.
- Configuration/module params:
  `always_invalidate`, `max_chunk_size`, `sess_queue_depth`; validated by `check_module_params()`. These directly shape MR layout, response behavior, and immediate-data encoding capacity.
- Dependencies:
  shared protocol/core helpers from `rtrs-pri.h`/`rtrs.c`, sysfs/stats/trace helpers, RDMA CM + verbs, and caller-supplied callbacks in `struct rtrs_srv_ops`.
- Integration role:
  server-side top of the RTRS stack. It exposes a callback-oriented API where upper layers consume/write data in server-owned `chunks[]` and later complete via `rtrs_srv_resp_rdma()`.
- Risks:
  complex lifetime graph across `srv_ctx` -> `srv_sess` -> `srv_path` -> `srv_con`, with asynchronous CM/CQ/workqueue events. `always_invalidate` materially changes flow and MR accounting. Wait-list handling for full SQ (`rsp_wr_wait_list`), zombie-path timeout cleanup, and self-managed device/sysfs references are all failure-prone areas.
- Study notes:
  read in this order: connection handshake (`rtrs_rdma_connect()`), shared buffer registration (`map_cont_bufs()`), info exchange (`process_info_req()`), request receive path (`rtrs_srv_rdma_done()` -> `process_io_req()`), then response path (`rtrs_srv_resp_rdma()`).
