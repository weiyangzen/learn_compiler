# Research: sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_cq.c

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_cq.c`
Purpose: completion queue creation, destruction, notification arming, polling, and CQE flushing for QP teardown/reset.

Important symbols: `pvrdma_req_notify_cq()`, `pvrdma_create_cq()`, `pvrdma_destroy_cq()`, `pvrdma_poll_cq()`, `_pvrdma_flush_cqe()`, and internal `pvrdma_poll_one()`. The code supports both kernel and userspace CQs, with a page-directory-backed ring and optional user `umem`.

Dependencies/integration: depends on the command layer, page-directory helpers, ring helpers from `pvrdma_ring.h`, and CQ tables in `struct pvrdma_dev`. Completion interrupts in `pvrdma_main.c` dispatch to `ibcq.comp_handler`, while active polling reads CQEs directly here.

Risks/study notes: indexing into `dev->cq_tbl` is inconsistent: insertion uses `% max_cq`, but destruction clears `dev->cq_tbl[vcq->cq_handle]` directly. Refcount/completion-based teardown is carefully arranged to race safely with interrupt paths; that is the main lifecycle logic to study.
