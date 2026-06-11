# Research: sources/bpf-next/include/dt-bindings/memory/mediatek,mt8188-memory-port.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/memory/mediatek,mt8188-memory-port.h`
Purpose: MT8188 IOMMU binding map with software-reindexed larb IDs, per-port `MTK_M4U_ID(...)` encodings, DMA-region guidance, and comments splitting larbs across `iommu-vdo` vs `iommu-vpp`. It depends on [`mtk-memory-port.h`](#). Risks/study notes: hardware larb numbering differs from the exported software IDs, so comments like `larb19(21)` are important review anchors.
