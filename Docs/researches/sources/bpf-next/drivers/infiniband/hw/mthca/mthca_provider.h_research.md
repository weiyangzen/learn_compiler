# Research: sources/bpf-next/drivers/infiniband/hw/mthca/mthca_provider.h

Source group: `group-002003-ea9d4fa4ae75`
Grouped report: `Docs/researches/groups/group-002003-ea9d4fa4ae75_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_provider.h`
- Purpose: shared type definitions for provider-visible `mthca` objects and related constants.
- Important symbols: MR access flag bits `MTHCA_MPT_FLAG_*`; wrappers for `mthca_ucontext`, `mthca_mr`, `mthca_pd`, `mthca_eq`, `mthca_ah`, `mthca_cq`, `mthca_srq`, `mthca_qp`; lock/refcounting commentary documents CQ/QP lifetime rules.
- Dependencies: RDMA core types, DMA unmap helpers, and internal memfree/UAR types.
- Integration role: structural contract across provider, CQ/QP/SRQ/MR/AH implementations.
- Risks: several structs mix kernel bookkeeping with hardware-facing state; the locking comment is essential because correctness depends on a nontrivial nested-lock and refcount discipline.
- Study notes: Arbel-only and kernel/userspace-specific fields are embedded directly in common structs rather than split by hardware generation.
