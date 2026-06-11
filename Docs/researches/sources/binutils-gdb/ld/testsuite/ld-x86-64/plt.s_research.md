# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/plt.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/plt.s`
Purpose: non-annotated calls `call fn1` and `call fn2` from `_start`. Integration role is baseline linker PLT insertion for undefined functions. Risk/study note: assembler emits direct call relocations; linker decides PLT.
