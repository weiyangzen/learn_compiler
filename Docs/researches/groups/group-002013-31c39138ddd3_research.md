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

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-clt.h`
- Purpose: client-private declarations for session/path/request/state/stat structures plus sysfs/stats function prototypes.
- Important symbols:
  `enum rtrs_clt_state`, `enum rtrs_mp_policy`, `struct rtrs_clt_sess`, `struct rtrs_clt_path`, `struct rtrs_clt_io_req`, `struct rtrs_permit`, `struct rtrs_clt_con`.
- Key layout details:
  `rtrs_clt_sess` holds RCU-protected `paths_list`, per-CPU round-robin cursor `pcpu_path`, permit storage/bitmap, reconnect policy, sysfs device, and multipath policy.
  `rtrs_clt_path` holds connection state, request array, remote buffers, reconnect work items, stats, and cached HCA metadata.
- Dependencies:
  includes `linux/device.h` plus protocol/common transport internals from `rtrs-pri.h`.
- Integration role:
  shared contract between `rtrs-clt.c`, stats/sysfs code, and any trace/helpers needing client-private structures.
- Risks:
  many fields are touched from softirq/workqueue/process context; the header itself documents little locking, so readers must infer synchronization from `.c`.
- Study notes:
  understand `permit_size()`/`get_permit()` because permits include caller PDU tail space and index directly into per-path request slots.

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-log.h`
- Purpose: thin logging wrapper that prefixes messages with session name.
- Important symbols:
  `rtrs_err`, `rtrs_err_rl`, `rtrs_wrn`, `rtrs_wrn_rl`, `rtrs_info`, `rtrs_info_rl`, all built on `rtrs_log`.
- Dependencies:
  expects `obj->sessname` and kernel printk helpers.
- Integration role:
  standardizes client/server/core logging without repeating session formatting.
- Risks:
  macros assume the passed object has a `sessname` member; misuse is a compile-time/semantic hazard.
- Study notes:
  rate-limited variants are used heavily in fast/error paths to contain noisy RDMA failures.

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

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-srv-stats.c`
- Purpose: minimal server stats implementation for RDMA counters exposed via sysfs.
- Important symbols:
  `rtrs_srv_reset_rdma_stats()` zeroes per-CPU counters; `rtrs_srv_stats_rdma_to_str()` aggregates per-CPU read/write counts and bytes into one line.
- Dependencies:
  `struct rtrs_srv_stats` / `rtrs_srv_stats_rdma_stats` from `rtrs-srv.h`; `for_each_possible_cpu`, `sysfs_emit`.
- Integration role:
  backing logic for the `rdma` stats attribute defined in `rtrs-srv-sysfs.c`.
- Risks:
  aggregation is lockless and approximate by design; reset only accepts `"1"` via the generated sysfs store helper.
- Study notes:
  the stats surface is intentionally much smaller than the client-side stats API in this subset.

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-srv-sysfs.c`
- Purpose: server sysfs object model for per-session path metadata and stats, including a writable disconnect trigger.
- Important symbols:
  path attrs `hca_name`, `hca_port`, `src_addr`, `dst_addr`, `disconnect`; root-folder helpers `rtrs_srv_create_once_sysfs_root_folders()` / destroy; stats group creation via `STAT_ATTR`.
- Dependencies:
  server-private types from `rtrs-srv.h`, shared logging/helpers from `rtrs-pri.h`/`rtrs-log.h`, generic kobject/device/sysfs APIs.
- Integration role:
  exports runtime observability/control for live server paths. `disconnect_store()` removes its own sysfs file first, then calls `close_path()` to avoid deadlock.
- Risks:
  lifetime management is subtle: root device/kobject folders are reference-counted by `srv->dev_ref`; `kobject_put()` ordering matters. Address labels are slightly counterintuitive: `src_addr_show()` prints `dst_addr`, and `dst_addr_show()` prints `src_addr`, reflecting peer/local naming from server perspective.
- Study notes:
  useful for understanding how a single server session acquires a shared device node with per-path children and nested `stats/`.

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-srv-trace.c`
- Purpose: tracepoint instantiation unit for server trace events.
- Important symbols:
  `CREATE_TRACE_POINTS` before including `rtrs-srv-trace.h`.
- Dependencies:
  includes `rtrs.h`, `rtrs-pri.h`, `rtrs-srv.h` so helper types/macros used by trace definitions are visible.
- Integration role:
  required by Linux tracepoint build pattern; no runtime logic beyond generating tracepoint symbols.
- Risks:
  none beyond normal trace header/include ordering constraints.
- Study notes:
  pair with `rtrs-srv-trace.h`; all interesting content lives in the header.

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-srv-trace.h`
- Purpose: server tracepoint definitions, currently focused on IO response IMM sending.
- Important symbols:
  `TRACE_DEFINE_ENUM` for server states, `show_rtrs_srv_state()`, and `TRACE_EVENT(send_io_resp_imm, ...)`.
- Captured fields:
  request direction, invalidate flags, `msg_id`, `wr_cnt`, `signal_interval`, server path state, errno, and session name.
- Dependencies:
  Linux tracepoint API and forward declarations for server types.
- Integration role:
  instrumentation hook used in `rtrs-srv.c` before composing RDMA/IMM responses.
- Risks:
  trace payload copies `kobject_name(&srv_path->kobj)` into a fixed `NAME_MAX` array; safe here but worth noting as it assumes the kobject name is already established.
- Study notes:
  the tracepoint is good for reconstructing response behavior under `always_invalidate` vs per-request invalidation.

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

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-srv.h`
- Purpose: server-private declarations for states, session/path/operation/MR/stat structures and sysfs/stats prototypes.
- Important symbols:
  `enum rtrs_srv_state`, `struct rtrs_srv_ctx`, `struct rtrs_srv_sess`, `struct rtrs_srv_path`, `struct rtrs_srv_con`, `struct rtrs_srv_op`, `struct rtrs_srv_mr`.
- Key layout details:
  `rtrs_srv_op` is the per-IO token passed to upper layers and later back into `rtrs_srv_resp_rdma()`.
  `rtrs_srv_path` owns CQ vector placement, MR array, DMA addresses, inflight percpu-ref, stats kobject, and close work.
- Dependencies:
  `linux/device.h`, `linux/refcount.h`, `linux/percpu.h`, shared internals from `rtrs-pri.h`.
- Integration role:
  shared internal contract for `rtrs-srv.c`, stats, sysfs, and trace code.
- Risks:
  `rtrs_srv_update_rdma_stats()` uses per-CPU stats without barriers; fine for stats, not exact accounting.
- Study notes:
  compare with `rtrs-clt.h`; the server side uses explicit `rtrs_srv_op` and backing `chunks[]`, while the client side tracks per-request remote buffers and permits.

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs.c`
- Purpose: common RTRS core utilities shared by client and server: information-unit allocation/posting, CQ/QP creation, heartbeat transport, address parsing/formatting, and RDMA-device/PD pooling.
- Important symbols:
  `rtrs_iu_alloc/free/post_recv/post_send/post_rdma_write_imm()`,
  `rtrs_cq_qp_create()/destroy()`,
  heartbeat helpers `rtrs_init_hb()/start_hb()/stop_hb()/send_hb_ack()`,
  address helpers `rtrs_addr_to_sockaddr()/sockaddr_to_str()/rtrs_addr_to_str()`,
  RDMA device pool helpers `rtrs_rdma_dev_pd_*`, `rtrs_ib_dev_find_or_add()/put()`.
- Dependencies:
  generic kernel memory/network helpers, RDMA verbs/CM through `rtrs-pri.h`, and logging macros.
- Integration role:
  infrastructure layer under both `rtrs-clt.c` and `rtrs-srv.c`; it centralizes recurring RDMA boilerplate and device reuse.
- Risks:
  helper correctness is ABI-critical: zero-length SGE checks, QP event forwarding via `rdma_notify()`, heartbeat scheduling, and PD pool reference counting. `rtrs_ib_dev_find_or_add()` matches devices by `node_guid`, which is an important identity assumption.
- Study notes:
  this file explains many “magic” helpers used elsewhere. The heartbeat path is minimal: send empty RDMA WRITE with IMM on connection 0 and rely on peer callbacks for recovery.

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

## `sources/bpf-next/drivers/infiniband/ulp/srp/Kbuild`
- Purpose: build rule for the SRP ULP.
- Important configuration:
  `obj-$(CONFIG_INFINIBAND_SRP) += ib_srp.o`
- Integration role:
  ties the `INFINIBAND_SRP` Kconfig symbol to the `ib_srp` object build.
- Risks:
  none in this snippet; it is a simple conditional object list.
- Study notes:
  included here only as build metadata for a neighboring ULP, not directly related to RTRS.

## `sources/bpf-next/drivers/infiniband/ulp/srp/Kconfig`
- Purpose: Kconfig entry enabling the SRP (SCSI RDMA Protocol) driver.
- Important configuration:
  `config INFINIBAND_SRP` is `tristate`, depends on `SCSI && INFINIBAND_ADDR_TRANS`, and selects `SCSI_SRP_ATTRS`.
- Integration role:
  kernel configuration surface for building/loading SRP support.
- Risks:
  no code here; only dependency resolution and user-facing help text.
- Study notes:
  this file is orthogonal to RTRS but shows how sibling ULPs are surfaced in kernel config.
