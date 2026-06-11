# Research: sources/binutils-gdb/gdb/features/arc/v1-aux.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/arc/v1-aux.c`
Purpose: generated builder for ARC v1 auxiliary registers. Important symbols/config: `status32_type` bit layout plus registers `pc`, `status32`, `lp_start`, `lp_end`, `bta`. Dependencies/integration: complements ARC core registers with control-flow and status state. Risks/study: field packing differs from ARC v2, so version confusion would corrupt status decoding.
