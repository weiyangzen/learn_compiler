# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/mr.c

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/mr.c`
Purpose: generic memory-region implementation for `rdmavt`, including lkey/rkey allocation, DMA MR support, user MR registration, FRMR-like alloc/map flow, and SGE/rkey validation.

Important symbols: `rvt_driver_mr_init()`, `rvt_get_dma_mr()`, `rvt_reg_user_mr()`, `rvt_dereg_mr()`, `rvt_alloc_mr()`, `rvt_map_mr_sg()`, `rvt_fast_reg_mr()`, `rvt_invalidate_rkey()`, `rvt_lkey_ok()`, and `rvt_rkey_ok()`. The lkey table is RCU-protected and indexed by high bits of the 32-bit key.

Dependencies/integration: uses `ib_umem`, scatterlist iteration, RCU, per-CPU refs, and `rvt_qp_iter()` cleanup callbacks to invalidate lingering QP references during deregistration. This is central reusable transport logic for memory access validation.

Risks/study notes: key publication/freeing is carefully ordered with `rcu_assign_pointer()` and `lkey_published` checks. Deregistration can return `-EBUSY` after timeout if references remain, unlike PVRDMA which tends to hide cleanup failures. Zero `lkey/rkey` is a special unrestricted DMA MR path for kernel PDs only.
