# Research: sources/binutils-gdb/gdb/features/arm/arm-m-profile.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/arm/arm-m-profile.c`
Purpose: generated builder for standard ARM M-profile core state without FPA padding. Important symbols/config: `r0`-`pc`, then forced `regnum = 25` for `xpsr`. Dependencies/integration: compact M-profile base feature for Cortex-M style targets. Risks/study: `xpsr` numbering still preserves historic layout assumptions.
