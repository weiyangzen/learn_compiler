# Research: sources/binutils-gdb/gdb/features/i386/32bit-segments.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/i386/32bit-segments.c`
Purpose: generated builder for 32-bit x86 segment-base extension state. Important symbols/config: `fs_base`, `gs_base`, both 32-bit `int`. Dependencies/integration: additive feature exposing base addresses not present in the old segment-selector core block. Risks/study: named as `int`, not pointer, reflecting wire format rather than stronger semantic typing.
