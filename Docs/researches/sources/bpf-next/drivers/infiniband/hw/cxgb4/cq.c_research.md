# Research: sources/bpf-next/drivers/infiniband/hw/cxgb4/cq.c

Source group: `group-001976-db04570b7809`
Grouped report: `Docs/researches/groups/group-001976-db04570b7809_research.md`

## `sources/bpf-next/drivers/infiniband/hw/cxgb4/cq.c`
- Purpose: completion queue implementation for cxgb4 iWARP. It creates/destroys HW CQs, polls CQEs, translates adapter CQEs into `ib_wc`, and synthesizes software CQEs for flush/error paths.
- Important symbols/configuration: `create_cq()`/`destroy_cq()`, `poll_cq()`/`c4iw_poll_cq()`, `c4iw_flush_hw_cq()`, `c4iw_flush_sq()`, `c4iw_flush_rq()`, `insert_sq_cqe()`, `insert_recv_cqe()`, and SRQ helpers `reap_srq_cqe()` / `post_pending_srq_wrs()`. User CQs may use 32-byte CQEs via `ucontext->is_32b_cqe`.
- Dependencies: firmware resource WRs (`fw_ri_res_wr`), DMA-coherent CQ memory, T4 queue helpers from `t4.h`, xarray CQ registration in `rhp->cqs`, and QP/SRQ state under `qhp->lock`/`srq->lock`.
- Integration role: sits between low-level CQ ring formats and RDMA core completion semantics. It also supports async cleanup flows from CM/QP teardown by converting flushed or out-of-order hardware completions into software-visible CQEs.
- Risks: correctness depends on subtle ordering rules for unsignaled WRs, READ response translation, and out-of-order completion buffering in `sw_sq`. Lock hierarchy matters: CQ lock before QP lock, and optionally SRQ lock. Mis-handling `oldest_read` or `flush_cidx` would corrupt completion accounting.
- Study notes: read `poll_cq()` carefully; it is the main semantic bridge. READ completions are rewritten from `FW_RI_READ_RESP` into synthetic `FW_RI_READ_REQ`-style send completions, and error CQEs set WQ error state which later changes WC status mapping.
