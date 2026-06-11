# Research: sources/bpf-next/include/dt-bindings/memory/mt8167-larb-port.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/memory/mt8167-larb-port.h`
Purpose: MT8167 M4U port map over three larbs. It mixes camera and VENC traffic on larb1 and places VDEC on larb2, all encoded with `MTK_M4U_ID(...)`. Dependency is [`mtk-memory-port.h`](#). Risks/study notes: the mixed-function larb1 layout is less regular than newer SoCs and easy to misread.
