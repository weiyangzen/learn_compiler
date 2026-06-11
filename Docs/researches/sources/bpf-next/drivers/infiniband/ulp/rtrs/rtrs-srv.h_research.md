# Research: sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-srv.h

Source group: `group-002013-31c39138ddd3`
Grouped report: `Docs/researches/groups/group-002013-31c39138ddd3_research.md`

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
