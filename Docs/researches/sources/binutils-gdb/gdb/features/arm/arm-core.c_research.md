# Research: sources/binutils-gdb/gdb/features/arm/arm-core.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/arm/arm-core.c`
Purpose: generated builder for classic ARM core registers. Important symbols/config: `r0`-`r12`, `sp`, `lr`, `pc`, then forced `regnum = 25` for `cpsr`. Dependencies/integration: base ARM feature; historical `cpsr` placement preserves old packet layouts. Risks/study: the explicit jump to reg 25 is the key compatibility rule and is easy to miss in consumers.
