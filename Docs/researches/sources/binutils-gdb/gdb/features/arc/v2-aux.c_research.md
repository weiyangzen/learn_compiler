# Research: sources/binutils-gdb/gdb/features/arc/v2-aux.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/arc/v2-aux.c`
Purpose: generated builder for ARC v2 auxiliary registers. Important symbols/config: wider `status32_type` field set including `RB`, `US`, `IE`, plus `pc`, `status32`, loop and branch target registers. Dependencies/integration: ARC v2 control/status companion to the core register feature. Risks/study: notable divergence from v1 is the `E` field width and extra status flags; consumers must not reuse v1 decoders.
