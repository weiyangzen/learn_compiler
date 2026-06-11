# Research: sources/bpf-next/include/dt-bindings/memory/mt2701-larb-port.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/memory/mt2701-larb-port.h`
Purpose: MT2701 generation-1 M4U port numbering. Unlike later SoCs, it encodes flat port numbers using larb offsets (`LARB*_PORT_OFFSET`, `MT2701_M4U_ID_LARB*`) rather than the later `(larb<<5)|port` scheme. No shared include dependency is used. Risks/study notes: this generation difference is the key thing to remember; do not apply `MTK_M4U_ID` assumptions here.
