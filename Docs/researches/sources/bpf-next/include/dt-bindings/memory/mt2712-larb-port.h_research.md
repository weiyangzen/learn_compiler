# Research: sources/bpf-next/include/dt-bindings/memory/mt2712-larb-port.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/memory/mt2712-larb-port.h`
Purpose: MT2712 M4U port map across ten larbs. It uses `MTK_M4U_ID(...)` and covers display, VDEC, camera, VENC, JPEG, MDP, and TV/video blocks. Dependency is [`mtk-memory-port.h`](#). Risks/study notes: the header is straightforward but still SoC-specific despite using very generic symbol names.
