# Research: sources/binutils-gdb/gdb/features/aarch64-fpmr.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/aarch64-fpmr.c`
Purpose: generated builder for the AArch64 FP8/FPMR register feature. Important symbols/config: enums `fp8_fmt`, `osc`, `osm`, flags type `fpmr_flags`, single register `fpmr`. Dependencies/integration: extends the AArch64 target description with typed decoding of newer FP8 control fields. Risks/study: typed bitfields rely on exact bit positions and enum values; any architectural revision requires XML regeneration, not manual C edits.
