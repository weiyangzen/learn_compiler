# Research: sources/binutils-gdb/gdb/features/arm/arm-fpa.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/arm/arm-fpa.c`
Purpose: generated builder for legacy ARM FPA floating-point state. Important symbols/config: `regnum = 16`, registers `f0`-`f7` as `arm_fpa_ext`, plus `fps`. Dependencies/integration: inserted between ARM core `pc` and `cpsr` to match historic remote packet layout. Risks/study: legacy feature; numbering is the real reason it exists as a separate block.
