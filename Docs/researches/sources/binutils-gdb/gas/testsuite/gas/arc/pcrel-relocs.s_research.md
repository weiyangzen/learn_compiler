# Research: sources/binutils-gdb/gas/testsuite/gas/arc/pcrel-relocs.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/pcrel-relocs.s`
Purpose: branch PC-relative relocation test. Important symbols/config: `.cpu HS`, `bne/blne/b/bl/bl_s @printf`. Dependencies: branch relocation selection for conditional/unconditional short/long forms. Integration role: validates non-PLT external branch relocation kinds. Risks/study: pairs naturally with `plt-relocs.s`.
