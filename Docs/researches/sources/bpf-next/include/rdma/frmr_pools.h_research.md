# Research: sources/bpf-next/include/rdma/frmr_pools.h

Source group: `group-003842-83cfb21e1d25`
Grouped report: `Docs/researches/groups/group-003842-83cfb21e1d25_research.md`

## `sources/bpf-next/include/rdma/frmr_pools.h`
Purpose: small RDMA FRMR pool management interface, apparently vendor-extensible and new enough to carry 2025 NVIDIA copyright. Important symbols: `struct ib_frmr_key` describes pool identity/capabilities (`vendor_key`, `kernel_vendor_key`, `num_dma_blocks`, `access_flags`, `ats`), `struct ib_frmr_pool_ops` supplies backend creation/destruction/key-build hooks, and the exported lifecycle/stack operations are `ib_frmr_pools_init/cleanup/pop/push()`. Dependencies/integration: couples generic `ib_device` / `ib_mr` objects to provider-specific FRMR handle creation; `kernel_vendor_key` marks kernel-only pools. Risks are key identity mismatches across providers, unclear ownership of `u32 handles`, and limited visible semantics for `pop/push`; study note: follow implementers of `build_key()` to see how pools are partitioned.
