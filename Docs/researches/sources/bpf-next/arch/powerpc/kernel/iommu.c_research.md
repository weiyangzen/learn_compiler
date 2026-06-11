# Research: sources/bpf-next/arch/powerpc/kernel/iommu.c

Source group: `group-000821-d521aeff663a`
Grouped report: `Docs/researches/groups/group-000821-d521aeff663a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/iommu.c`
Purpose: core PowerPC IOMMU/TCE table management for DMA mapping, scatter-gather merging, coherent allocation, debug/fault-injection hooks, and optional Linux IOMMU API integration.

Important symbols/configuration: `iommu_range_alloc()` allocates bitmap-backed TCE slots across per-pool/large-pool regions with mask/alignment handling; `iommu_alloc()` programs hardware through `tbl->it_ops->set`; `ppc_iommu_map_sg()` merges SG entries unless `novmerge`; `iommu_init_table()` builds bitmap/pool state and reserves top quarter for large allocs. Boot params `iommu=novmerge|vmerge` and `fail_iommu=` affect behavior; `CONFIG_FAIL_IOMMU`, `CONFIG_IOMMU_DEBUGFS`, `CONFIG_IOMMU_API`, and platform configs add large subsystems.

Dependencies/integration: depends on `struct iommu_table`, `it_ops` callbacks (`set/clear/flush/get/xchg_no_kill/free`), DMA API helpers, scatterlist APIs, kref lifetime, PCI/VIO buses, and optional SPAPR IOMMU domain/group plumbing.

Risks: pool-hint allocator is concurrency-sensitive and bitmap corruption would be catastrophic; SG failure unwind uses partially built DMA segments and must stay aligned with merge logic; crash-dump/fadump table preservation has special semantics and reserved ranges matter for correctness.

Study notes: separate the file into four concerns: allocation bitmap logic, DMA map/unmap front-ends, table lifetime/reservation, and `CONFIG_IOMMU_API` registration; the `it_ops` contract is the real hardware boundary.
