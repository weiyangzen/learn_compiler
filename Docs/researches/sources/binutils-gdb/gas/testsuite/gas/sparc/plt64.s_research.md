# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/plt64.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/plt64.s`
Purpose: 64-bit PLT relocation coverage. Important symbols/config: `%r_plt64`, `.xword`, `.uaxword`, and a remaining `%r_plt32(bar + 4)`. Dependencies/integration: checks 64-bit relocation emission and mixed-width support. Risks/study notes: the mixed 32/64-bit data forms are deliberate.
