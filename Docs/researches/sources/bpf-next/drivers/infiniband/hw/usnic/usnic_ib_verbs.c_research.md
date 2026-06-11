# Research: sources/bpf-next/drivers/infiniband/hw/usnic/usnic_ib_verbs.c

Source group: `group-002006-7fc7acca3f78`
Grouped report: `Docs/researches/groups/group-002006-7fc7acca3f78_research.md`

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_ib_verbs.c`
Purpose: usNIC’s RDMA verbs implementation, intentionally much narrower than QEDR and centered on UD QPs backed by VF resources and BAR mmap. Important symbols: `min_transport_spec`, `usnic_ib_query_*`, `usnic_ib_alloc/dealloc_pd`, `usnic_ib_create/destroy_qp`, `usnic_ib_modify_qp`, `usnic_ib_reg/dereg_mr`, `usnic_ib_alloc/dealloc_ucontext`, `usnic_ib_mmap`; helper paths allocate a QP group on a suitable VF and return queue/BAR metadata through `usnic_ib_create_qp_resp`. Dependencies/integration: depends on UIOM for memory registration, QP-group logic for transport/filter/resource management, and RDMA core for `ib_device_ops`. Risks/study notes: only `IB_QPT_UD` is supported, CQ objects are effectively placeholders, MR keys are always zero, and user ABI correctness hinges on VF/resource selection plus BAR mapping.
