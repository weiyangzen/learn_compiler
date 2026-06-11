# Research: sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-clt.c

Source group: `group-002013-31c39138ddd3`
Grouped report: `Docs/researches/groups/group-002013-31c39138ddd3_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-clt.c`
- Purpose: RTRS client transport implementation. It owns session/path lifecycle, RDMA CM connection setup, request submission, heartbeat, failover, reconnect, sysfs-driven path management, and module init/exit.
- Important symbols:
  `rtrs_clt_open()/close()/request()/query()`, permit allocator `rtrs_clt_get_permit()/put_permit()`, state machine helpers `rtrs_clt_change_state*()`, request builders `rtrs_clt_read_req()/write_req()`, reconnect workers, and CQ/CM callbacks like `rtrs_clt_rdma_done()` / `rtrs_clt_rdma_cm_handler()`.
- Configuration/constants:
  `RTRS_CONNECT_TIMEOUT_MS`, reconnect backoff/jitter, `RTRS_MAX_SEGMENTS`, `FIRST_CONN`; per-path queueing depends on server-advertised `queue_depth`, `max_hdr_size`, `max_io_size`, and `RTRS_MSG_NEW_RKEY_F`.
- Dependencies:
  heavy use of RDMA core (`rdma_cm`, `ib_verbs`), common RTRS helpers from `rtrs.c`, protocol structs/helpers from `rtrs-pri.h`, logging macros, sysfs/stats helpers declared in `rtrs-clt.h`, and tracepoints from `rtrs-clt-trace.h`.
- Integration role:
  client-side top of the RTRS stack. It translates upper-layer requests into RDMA READ/WRITE-with-IMM operations, selects paths via multipath policy, and consumes server protocol messages (`INFO_RSP`, `RKEY_RSP`, IMM responses).
- Risks:
  concurrency is dense: RCU over `paths_list`, per-CPU path cursors, waitqueues, async CM/CQ callbacks, refcounted request completion, and workqueue-driven teardown/reconnect. Ordering around `stop_and_destroy_conns()`, failover reuse of request objects, and invalidation/refcount handling is especially fragile.
- Study notes:
  follow the path lifecycle first: `alloc_path()` -> `init_path()` -> `init_conns()` -> `rtrs_send_path_info()` -> `CONNECTED`; then read IO flow `rtrs_clt_request()` -> `*_req()` -> `rtrs_clt_rdma_done()` -> `process_io_rsp()` -> `complete_rdma_req()`. The multipath iterator and permit bitmap are core client-side scheduling mechanisms.
