# Research: sources/bpf-next/include/dt-bindings/memory/mediatek,mt8189-memory-port.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/memory/mediatek,mt8189-memory-port.h`
Purpose: MT8189 IOMMU port map with standard larbs plus fake larbs for GCE, secure heaps, WFD, and APU. It includes [`mtk-memory-port.h`](#) and mostly uses `MTK_M4U_ID(...)`, but the visible `MTK_IFAIOMMU_PERI_ID(0, 26)` call does not match the one-argument helper in the shared header. Risks/study notes: fake larb namespaces are intentional ABI here, and the helper-signature mismatch is a visible integration risk in this subset.
