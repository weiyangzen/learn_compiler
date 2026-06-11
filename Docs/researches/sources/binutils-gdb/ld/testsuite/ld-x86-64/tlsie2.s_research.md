# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsie2.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsie2.s`
Purpose: loads address of GOTTP offset slot with `leaq foo@GOTTPOFF`, then dereferences it. Integration role is testing alternative addressing of IE relocations. Study note: indirection through loaded GOT slot differs from direct use in file 1.
