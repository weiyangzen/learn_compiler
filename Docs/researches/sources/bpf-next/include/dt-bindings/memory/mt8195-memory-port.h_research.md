# Research: sources/bpf-next/include/dt-bindings/memory/mt8195-memory-port.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/memory/mt8195-memory-port.h`
Purpose: large MT8195 IOMMU binding map with explicit comments for 16 GB DMA partitioning and split ownership between two IOMMU HWs (`iommu-vdo` vs `iommu-vpp`). It uses `MTK_M4U_ID(...)` and infra IDs via `MTK_IFAIOMMU_PERI_ID(...)`. Risks/study notes: this file is topology-heavy; larb-to-IOMMU ownership and later infra ports are the main integration details to verify.
