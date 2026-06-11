# Research: sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_verbs.c

Source group: `group-002005-8264556680fa`
Grouped report: `Docs/researches/groups/group-002005-8264556680fa_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_verbs.c`
- **Purpose:** Core Emulex `ocrdma` verbs implementation: reports device/port capabilities, manages user contexts and `mmap` windows, allocates/deallocates PD/CQ/QP/SRQ/MR objects, builds HW WQEs/RQEs, and translates HW CQEs into `ib_wc` completions.
- **Important symbols/configuration:** `ocrdma_query_device/port`, `_ocrdma_alloc_pd`, `ocrdma_alloc_ucontext`, `ocrdma_mmap`, `ocrdma_create_cq/qp/srq`, `ocrdma_reg_user_mr`, `ocrdma_post_send/recv`, `ocrdma_poll_cq`; heavy use of mailbox helpers (`ocrdma_mbx_*`), driver-private state (`dev->attr`, `dev->pd_mgr`, `dev->qp_tbl`, `dev->cq_tbl`), and user ABI structs from `<rdma/ocrdma-abi.h>`.
- **Dependencies / integration / risks / study notes:** Depends on RDMA core APIs (`ib_umem`, `ib_copy_to_udata`, `rdma_ah_*`, `ib_modify_qp_is_ok`), kernel DMA/mmap helpers, and unseen hardware mailbox/ring helpers from `ocrdma_hw.h`; integrates as the provider-facing verbs backend for OCRDMA. Risks worth studying: `ocrdma_reg_user_mr()` frees `mr` on several `umem`-after-allocation errors without an obvious `ib_umem_release()`, AH-table mmap bookkeeping mixes `virt_to_phys()` on add with DMA address on delete, and CQ polling/discard paths rely on strict QP/CQ table consistency (`BUG_ON(qp == NULL)` on CQE decode).
