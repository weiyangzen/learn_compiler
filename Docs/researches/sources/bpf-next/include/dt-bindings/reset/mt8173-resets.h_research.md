# Research: sources/bpf-next/include/dt-bindings/reset/mt8173-resets.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/mt8173-resets.h`
Purpose: MT8173 reset IDs for `INFRACFG`, `MMSYS`, and `PERICFG`. Important symbols include the lone display reset `MT8173_MMSYS_SW0_RST_B_DISP_DSI0`, showing that some subsystems expose only a narrow reset surface here. Dependencies/integration: DT-facing constants shared between board DTS files and the MT8173 reset implementation. Risks/study notes: subsystem coverage is uneven; `RST_B` naming in MMSYS suggests active-low hardware semantics, so numeric IDs should not be interpreted without controller knowledge.
