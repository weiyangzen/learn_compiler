# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/hidden1.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/hidden1.s`
Purpose: tests RIP-relative address materialization of weak hidden symbol `foo` from function `bar`. Integration role is symbol-visibility relocation behavior for hidden weak functions. Study note: hidden visibility should suppress interposition/PLT semantics even though `foo` is weak.
