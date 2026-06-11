# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/mixed1a.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/mixed1a.s`
Purpose: reads `foo(%rip)` in compare-immediate form. Integration role is probably mixed code/data relocation test when paired with `mixed1b.s`. Study note: the data symbol in the companion file actually contains a pointer to a string, not raw scalar data.
