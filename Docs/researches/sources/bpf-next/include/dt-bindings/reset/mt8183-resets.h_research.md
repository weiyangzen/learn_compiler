# Research: sources/bpf-next/include/dt-bindings/reset/mt8183-resets.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/mt8183-resets.h`
Purpose: Large MT8183 reset catalog spanning `INFRACFG_AO`, `MMSYS`, and `TOPRGU`. Important symbols include a dense `INFRACFG_AO` namespace up to `MT8183_INFRACFG_SW_RST_NUM 128` plus top-level multimedia/domain resets in `TOPRGU`. Dependencies/integration: used by DTS reset cells for always-on infra, display, and top reset-generator blocks. Risks/study notes: this file mixes several reset register words into one namespace; the large sparse ranges and `*_SW_RST_NUM` constants are part of binding ABI and should not be renumbered.
