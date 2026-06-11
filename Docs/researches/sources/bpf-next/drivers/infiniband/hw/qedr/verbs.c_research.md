# Research: sources/bpf-next/drivers/infiniband/hw/qedr/verbs.c

Source group: `group-002006-7fc7acca3f78`
Grouped report: `Docs/researches/groups/group-002006-7fc7acca3f78_research.md`

## `sources/bpf-next/drivers/infiniband/hw/qedr/verbs.c`
Purpose: main QEDR RDMA verbs implementation for QLogic/QED hardware, covering device/port queries, user context and mmap, PD/XRCD/CQ/QP/SRQ/MR lifecycle, WR posting, CQ polling, and QP state transitions for both RoCE and iWARP. Important symbols: `qedr_alloc_ucontext`, `qedr_mmap`, `qedr_create_cq`, `qedr_create_qp`, `qedr_modify_qp`, `qedr_post_send`, `qedr_post_recv`, `qedr_poll_cq`, `qedr_reg_user_mr`; helper machinery includes PBL management (`qedr_prepare_pbl_tbl`, `qedr_alloc_pbl_tbl`, `qedr_populate_pbls`), doorbell recovery hooks, and CQE/WQE encoding. Dependencies/integration: heavily tied to `dev->ops->rdma_*` / `common->chain_*` firmware ops, RDMA core APIs (`ib_umem`, `rdma_user_mmap_entry_*`, `ib_copy_validate_udata_in`), QED hardware HSI structs, and protocol-specific helpers from `qedr_roce_cm.h` / `qedr_iw_cm.h`. Risks/study notes: many error paths collapse to generic `-EINVAL`/`-EFAULT`, resource cleanup is subtle across user/kernel and RoCE/iWARP branches, CQ/QP teardown relies on notification counters and memory barriers, and MR/FMR/PBL handling is DMA/IOMMU-sensitive.
