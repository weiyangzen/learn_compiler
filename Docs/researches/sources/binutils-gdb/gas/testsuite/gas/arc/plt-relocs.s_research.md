# Research: sources/binutils-gdb/gas/testsuite/gas/arc/plt-relocs.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/plt-relocs.s`
Purpose: PLT relocation coverage for branches and ALU references. Important symbols/config: `.cpu HS`, `@printf@plt` in branches and `add r0,pcl,@printf@plt`. Dependencies: PLT relocation parsing and branch-vs-ALU encoding differences. Integration role: linker-facing relocation regression. Risks/study: contrasts with plain `pcrel-relocs.s`.
