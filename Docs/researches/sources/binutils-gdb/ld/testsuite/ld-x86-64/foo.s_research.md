# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/foo.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/foo.s`
Purpose: tiny definition of global function `foo` that clobbers `%ebx`. It is used as a simple callable target in linker relocation tests. Risk/study note: it omits prologue/return, so it is test scaffolding rather than meaningful executable logic.
