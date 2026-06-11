# Research: sources/binutils-gdb/gdb/features/arm/arm-vfpv2.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/arm/arm-vfpv2.c`
Purpose: generated builder for ARM VFPv2 floating-point state. Important symbols/config: `d0`-`d15` as `ieee_double`, `fpscr`, grouped as `float`. Dependencies/integration: optional FP extension for ARM targets with 16 double registers. Risks/study: straight mapping; compare with VFPv3 for the main scaling difference.
