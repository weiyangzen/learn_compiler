# Research: sources/bpf-next/drivers/infiniband/hw/irdma/verbs.h

Source group: `group-001994-20cb045b776d`
Grouped report: `Docs/researches/groups/group-001994-20cb045b776d_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/verbs.h`
- Purpose: local verbs-side data model and small helpers shared by `verbs.c` and related code.
- Important symbols/configuration:
  - Constants: `IRDMA_FLUSH_DELAY_MS`, `IRDMA_PKEY_TBL_SZ`, `IRDMA_DEFAULT_PKEY`, `IRDMA_SHADOW_PGCNT`.
  - Core structs: `irdma_ucontext`, `irdma_pd`, `irdma_ah`, `irdma_pbl`, `irdma_mr`, `irdma_srq`, `irdma_cq`, `irdma_qp`, `irdma_user_mmap_entry`.
  - Memory helper structs: `irdma_qp_mr`, `irdma_cq_mr`, `irdma_srq_mr`, `irdma_hmc_pble`, `irdma_cq_buf`.
  - Inline helpers: firmware version extractors and CQE-to-IB opcode translation (`set_ib_wc_op_sq()`, `set_ib_wc_op_rq()`, `set_ib_wc_op_rq_gen_3()`).
- Dependencies/integration:
  - Extends RDMA core objects (`ib_ucontext`, `ib_qp`, `ib_cq`, `ib_mr`, `ib_ah`, `ib_srq`) with driver-private state.
  - Encodes the ownership links used heavily in `verbs.c`: user mmap entries, PBLE bookkeeping, generated completions, push mappings, protocol-specific QP context.
- Risks:
  - Several structs pack many state bits and cross-links; lifetime mistakes can cascade because `irdma_qp`, `irdma_mr`, and `irdma_pbl` point at each other.
  - `irdma_av.macaddr[16]` is larger than Ethernet MAC width; that may be deliberate padding, but it is worth noting when comparing/copying.
- Study notes:
  - `irdma_pbl` is the central bridge between user memory registration and later QP/CQ/SRQ creation.
  - `irdma_qp` carries both protocol families through unions; the active branch depends on device mode and QP type.
