# Research: sources/binutils-gdb/gas/testsuite/gas/arm/movs-thumb1-reloc-local-armv7-m.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/movs-thumb1-reloc-local-armv7-m.s`
Purpose: Thumb-1 split-relocation test for `movs` on v7-M. Important symbols/config: `#:upper*/#:lower*` against local `bar`, large gap via `.space`. Dependencies: movs-specific relocation parser. Integration role: complements `adds` variant. Risks/study: local symbol and distance matter.
