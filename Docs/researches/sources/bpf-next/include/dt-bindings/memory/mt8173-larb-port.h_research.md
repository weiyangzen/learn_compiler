# Research: sources/bpf-next/include/dt-bindings/memory/mt8173-larb-port.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/memory/mt8173-larb-port.h`
Purpose: MT8173 M4U map spanning display, VDEC, camera, VENC/JPEG, a second display larb, and a CCU section. It includes [`mtk-memory-port.h`](#). Risks/study notes: the visible CCU definitions use `M4U_LARB7_ID`, but the file only defines larb IDs up to `M4U_LARB5_ID`; that unresolved macro is a concrete issue in the provided text.
