# Research: sources/binutils-gdb/gdb/features/arc/v1-core.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/arc/v1-core.c`
Purpose: generated builder for ARC v1 core register set. Important symbols/config: `r0`-`r25`, `gp/fp/sp`, `blink`, `lp_count`, `pcl`. Dependencies/integration: base ARC v1 register block to which auxiliary features are added. Risks/study: comments from XML about missing/reserved extension registers are absent here, so use XML for numbering rationale.
