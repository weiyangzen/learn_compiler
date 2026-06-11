# Research: sources/binutils-gdb/gdb/features/arm/arm-vfpv3.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/arm/arm-vfpv3.c`
Purpose: generated builder for ARM VFPv3 state. Important symbols/config: `d0`-`d31` plus `fpscr`. Dependencies/integration: larger FP extension used on targets with 32 double registers. Risks/study: same structure as VFPv2 but doubled width in register count, so wrong feature selection misaligns later regnums.
