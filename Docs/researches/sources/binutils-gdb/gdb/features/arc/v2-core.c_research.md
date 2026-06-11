# Research: sources/binutils-gdb/gdb/features/arc/v2-core.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/arc/v2-core.c`
Purpose: generated builder for ARC v2 core register set. Important symbols/config: `r0`-`r25`, `gp/fp/sp`, `r30`, `blink`, `lp_count`, `pcl`. Dependencies/integration: base ARC v2 register layout used with v2 auxiliary feature. Risks/study: `r30` sits among special registers for historical reasons; that ordering is protocol-sensitive.
