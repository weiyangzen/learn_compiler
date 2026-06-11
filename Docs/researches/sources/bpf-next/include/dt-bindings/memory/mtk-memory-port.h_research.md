# Research: sources/bpf-next/include/dt-bindings/memory/mtk-memory-port.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/memory/mtk-memory-port.h`
Purpose: shared MediaTek memory-port encoding helpers. It defines `MTK_LARB_NR_MAX`, `MTK_M4U_ID(larb, port)`, reverse extractors `MTK_M4U_TO_LARB/PORT`, and `MTK_IFAIOMMU_PERI_ID(port)` as a peri/infra alias. Integration role is the base dependency for most MediaTek larb-port headers. Risks/study notes: the encoding hardcodes a 5-bit port field and 32-larb maximum, so SoC headers must fit that shape.
