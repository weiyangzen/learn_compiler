# Research: sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-3.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-3.s`
Mixed code/data PC-relative test: instruction `%hi/%lo`, `%got(foo-.)($gp)`, then byte/half/quad data entries. The important dependency is GOT relocation handling for a PC-relative expression, which is a higher-risk combination than plain `%hi/%lo`.
