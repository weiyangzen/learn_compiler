# Research: sources/bpf-next/drivers/infiniband/hw/mthca/mthca_qp.c

Source group: `group-002003-ea9d4fa4ae75`
Grouped report: `Docs/researches/groups/group-002003-ea9d4fa4ae75_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_qp.c`
- Purpose: implements QP allocation, state transitions, query, WQE buffer sizing/allocation, special QPs, send/receive posting for both Tavor and Arbel, and QP table lifecycle.
- Important symbols: packed hardware contexts `mthca_qp_path`, `mthca_qp_context`, `mthca_qp_param`; posting helpers `get_send_wqe/get_recv_wqe`; transport/state conversion helpers; `mthca_alloc_qp`, `mthca_alloc_sqp`, `mthca_modify_qp`, `mthca_query_qp`, `mthca_tavor_post_*`, `mthca_arbel_post_*`.
- Dependencies: memfree tables and doorbells, CQ/SRQ/MR/UAR subsystems, WQE layout defs from `mthca_wqe.h`, firmware commands such as `MODIFY_QP`, `QUERY_QP`, `CONF_SPECIAL_QP`, `INIT_IB`, and CQ cleanup helpers.
- Integration role: core data-plane engine for RC/UC/UD and special SMI/GSI QPs; provider ops dispatch directly here.
- Risks: this file is concurrency-heavy and hardware-format-heavy. SQ/RQ bookkeeping, doorbell ordering (`wmb()`), CQ/QP lock ordering, memfree vs non-memfree posting semantics, and special-QP port bring-up/bring-down all interact. Bugs here can corrupt queues or deadlock teardown.
- Study notes: userspace QPs skip kernel buffer allocation and only compute layout/offsets; kernel QPs allocate and initialize actual WQE rings. Arbel uses doorbell records plus MMIO, while Tavor relies more directly on MMIO-linked chains.
