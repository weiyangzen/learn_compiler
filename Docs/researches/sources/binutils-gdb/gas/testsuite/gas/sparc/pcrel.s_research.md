# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/pcrel.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/pcrel.s`
Purpose: SPARC data-relocation test for `%r_disp8/16/32`. Important symbols/config: labels `1`, `2`, `3`, `4`, global `foo`, and data entries mixing raw symbol arithmetic with relocation wrappers. Dependencies/integration: verifies relocation emission in `.word/.byte/.half` and alignment-sensitive data layout. Risks/study notes: juxtaposing raw expressions and `%r_disp*` forms makes comparison straightforward.
