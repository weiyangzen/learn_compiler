# Research: sources/bpf-next/include/dt-bindings/memory/mt8186-memory-port.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/memory/mt8186-memory-port.h`
Purpose: MT8186 IOMMU port map plus comments documenting 16 GB DMA-region partitioning and CCU carve-outs. It uses direct `MTK_M4U_ID(larb, port)` encodings without separate larb-ID macros. Dependency is [`mtk-memory-port.h`](#). Risks/study notes: several larbs are partial/sparse in this file, and the region comments are documentation only, not enforced by the macros.
