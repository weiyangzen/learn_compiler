# Research: sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_mr.c

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_mr.c`
Purpose: memory region lifecycle for DMA MRs, user-registered MRs, and fast-reg/alloc MRs.

Important symbols: `pvrdma_get_dma_mr()`, `pvrdma_reg_user_mr()`, `pvrdma_alloc_mr()`, `pvrdma_dereg_mr()`, `pvrdma_map_mr_sg()`, and the internal `pvrdma_set_page()` callback. Each MR is represented as `struct pvrdma_user_mr`, even for kernel/DMA cases.

Dependencies/integration: uses `ib_umem`, page-directory helpers, the command path, and PD handles from `pvrdma_verbs.c`. Fast registration later consumes the page list written into `mr->pdir`.

Risks/study notes: `pvrdma_map_mr_sg()` only fills `mr->pages`; hardware publication happens later through QP send WQEs. Teardown always returns success after logging backend errors, so upper layers cannot distinguish partial cleanup failures.
