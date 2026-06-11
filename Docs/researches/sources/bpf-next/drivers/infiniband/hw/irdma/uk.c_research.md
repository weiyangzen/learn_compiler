# Research: sources/bpf-next/drivers/infiniband/hw/irdma/uk.c

Source group: `group-001993-8f6667264717`
Grouped report: `Docs/researches/groups/group-001993-8f6667264717_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/uk.c`
- Purpose: implements the shared “UK” queue logic used by kernel/user paths for WQE construction, queue initialization, CQ polling, and doorbell/ring handling.
- Important symbols:
  - WQE fragment/inline helpers: `irdma_set_fragment*`, `irdma_copy_inline_data*`, `irdma_fragcnt_to_quanta_sq`, `irdma_fragcnt_to_wqesize_rq`.
  - Queue allocation and posting: `irdma_qp_get_next_send_wqe`, `irdma_qp_get_next_recv_wqe`, `irdma_srq_get_next_recv_wqe`, `irdma_uk_qp_post_wr`.
  - Post operations: `irdma_uk_rdma_write`, `irdma_uk_rdma_read`, `irdma_uk_send`, `irdma_uk_inline_*`, atomic ops, receive posting, `irdma_nop`.
  - CQ path: `irdma_uk_cq_poll_cmpl`, `irdma_uk_cq_request_notification`, `irdma_uk_clean_cq`, `irdma_uk_cq_empty`.
  - Init/depth helpers: `irdma_get_wqe_shift`, `irdma_get_sqdepth`, `irdma_get_rqdepth`, `irdma_get_srqdepth`, `irdma_uk_qp_init`, `irdma_uk_srq_init`, `irdma_uk_cq_init`.
- Dependencies:
  - Uses the queue/ring structs and many bitfield macros from `user.h` and other low-level headers.
  - Hardware-generation branches are pervasive and select different WQE helper ops tables.
- Integration role:
  - This is the generic queue engine underneath higher layers like PUDA and verbs-style QP operations.
  - PUDA directly calls pieces of this layer such as `irdma_uk_qp_post_wr` and uses the same ring semantics.
- Risks:
  - CQ polling is complex, especially flush handling, extended CQE parsing, and Gen2/Gen3 differences.
  - Valid-bit polarity management and NOP padding are easy places for off-by-one or wrap bugs.
  - Inline-data packing differs materially between Gen1 and newer hardware.
- Study notes:
  - Start with `irdma_qp_get_next_send_wqe`, then one posting function, then `irdma_uk_cq_poll_cmpl`; that covers most queue invariants.
  - The ops tables `iw_wqe_uk_ops` and `iw_wqe_uk_ops_gen_1` explain many generation-specific branches elsewhere.
