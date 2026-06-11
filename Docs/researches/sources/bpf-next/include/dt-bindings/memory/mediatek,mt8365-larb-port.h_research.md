# Research: sources/bpf-next/include/dt-bindings/memory/mediatek,mt8365-larb-port.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/memory/mediatek,mt8365-larb-port.h`
Purpose: compact MT8365 M4U port map. It uses `MTK_M4U_ID(...)` for four larbs covering display/MDP, VENC/JPEG, camera/WPE/FD, and VDEC. Dependency is [`mtk-memory-port.h`](#). Risks/study notes: generic macro names like `M4U_PORT_DISP_OVL0` are SoC-local and will collide conceptually with other MediaTek headers if mixed.
