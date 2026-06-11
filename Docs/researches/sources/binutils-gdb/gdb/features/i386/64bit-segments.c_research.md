# Research: sources/binutils-gdb/gdb/features/i386/64bit-segments.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/i386/64bit-segments.c`
Purpose: generated builder for 64-bit x86 `fs_base`/`gs_base`. Important symbols/config: two 64-bit `int` registers. Dependencies/integration: additive segment-base feature on top of AMD64 core state. Risks/study: same note as 32-bit: semantic meaning is by name, not by stronger pointer typing.
