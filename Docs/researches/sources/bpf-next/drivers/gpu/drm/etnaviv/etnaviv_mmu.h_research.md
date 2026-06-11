# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_mmu.h

Source group: `group-001638-740f42d571b3`
Grouped report: `Docs/researches/groups/group-001638-740f42d571b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_mmu.h`
Purpose: public MMU API and shared data structures. It declares backend ops, global/context structs, protection flags, version enum, and exported mapping/context helpers.
Important symbols/config: `ETNAVIV_PROT_READ/WRITE`, `enum etnaviv_iommu_version`, `struct etnaviv_iommu_ops`, `struct etnaviv_iommu_global`, `struct etnaviv_iommu_context`, `ETNAVIV_PTA_SIZE`, `ETNAVIV_PTA_ENTRIES`, plus `etnaviv_iommu_context_get/put` and backend alloc helpers. The `union` in `etnaviv_iommu_global` captures mutually exclusive MMUv1 vs MMUv2 state.
Integration role: included by GPU, GEM, submit, and backend files as the stable MMU contract. Risks/study notes: `struct etnaviv_iommu_ops` includes an `init` callback that is not used in the visible implementation, while allocation happens via version switch; `cmdbuf_mapping` lifetime is explicitly tied to the context.
