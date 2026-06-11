# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/plt2.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/plt2.s`
Purpose: same as `plt.s` plus `cmpl $fn1, 8(%rsp)`, comparing against an immediate symbol. Integration role is mixing call relocations with immediate symbol relocation in one file. Study note: stack slot likely inspects return address/layout effects.
