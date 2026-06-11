# Research: sources/binutils-gdb/gdb/features/i386/64bit-core.xml

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/i386/64bit-core.xml`
Purpose: XML source for 64-bit x86 core state. Important symbols/config: same base register groups as the generated C, with `rip` as `code_ptr` and `eflags` as structured flags. Dependencies/integration: canonical source for generated core descriptions. Risks/study: empty EFLAGS bit 1 placeholder again preserves exact bit positions.
