# Research: sources/bpf-next/include/dt-bindings/reset/mt8135-resets.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/mt8135-resets.h`
Purpose: Older MediaTek MT8135 reset map covering `INFRACFG` and `PERICFG`. Important symbols are peripheral-oriented `MT8135_PERI_*_SW_RST` plus a small `INFRA` set for memory/system blocks. Dependencies/integration: exported to DTS bindings for the MT8135 reset controller. Risks/study notes: numbering jumps from low bits to 32+ in `INFRA`, indicating separate register words/bitfields; consumers must use domain-aware specifiers.
