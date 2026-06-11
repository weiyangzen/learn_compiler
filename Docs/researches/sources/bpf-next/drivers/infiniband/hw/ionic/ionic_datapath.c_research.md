# Research: sources/bpf-next/drivers/infiniband/hw/ionic/ionic_datapath.c

Source group: `group-001990-b23a153ead21`
Grouped report: `Docs/researches/groups/group-001990-b23a153ead21_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ionic/ionic_datapath.c`
- Purpose: hot-path RDMA queue handling for the AMD Pensando `ionic` driver: CQ polling, CQ notification arming, send/recv WR preparation, queue flushing, and doorbell submission.
- Important symbols: `ionic_poll_cq()` multiplexes across per-UDMA CQs in a virtual CQ; `ionic_poll_vcq_cq()` is the main CQE drain loop; `ionic_poll_recv()`, `ionic_poll_send()`, `ionic_comp_msn()`, and `ionic_comp_npg()` translate device CQEs into `ib_wc` and advance SQ/RQ state; `ionic_post_send_common()` and `ionic_post_recv_common()` validate state, build WQEs, ring queue doorbells, and trigger flush notifications.
- WQE construction is split by opcode/type: `ionic_prep_send[_ud]`, `ionic_prep_rdma`, `ionic_prep_atomic`, `ionic_prep_inv`, `ionic_prep_reg`, `ionic_prep_recv`. Common helpers `ionic_prep_inline()` and `ionic_prep_pld()` encode inline payload vs SGL payload and enforce max inline/max SGE and 2 GiB bounds.
- Dependencies/integration: tightly coupled to ABI definitions in `ionic_fw.h`, queue helpers in `ionic_queue.h`, object layout/locks in `ionic_ibdev.h`, and firmware doorbells via `ionic_dbell_ring()` from external code. CQ polling also relies on `dev->qp_tbl` xarray for `qid -> qp`.
- Risks: many correctness checks depend on metadata invariants (`wqe_id`, `rq_meta_head`, `sq_msn_idx`, flush lists); lock ordering matters (`cq->lock` plus `qp->sq_lock`/`rq_lock`); completion suppression for unsignaled sends means queue advancement and CQ generation are intentionally decoupled; flush handling is subtle because some flush CQEs only set hints (`sq_flush_rcvd`) and actual flush WCs are synthesized later.
- Study notes: trace the send lifecycle as `post_send -> prep_* -> doorbell -> CQE type SEND_MSN/SEND_NPG -> meta state -> ib_wc`; trace the receive lifecycle as `post_recv -> rq_meta posted -> RECV CQE -> `ib_wc`; note version-dependent opcode selection via `IONIC_OP()` but CQE/WQE layout here is still v1-shaped.
