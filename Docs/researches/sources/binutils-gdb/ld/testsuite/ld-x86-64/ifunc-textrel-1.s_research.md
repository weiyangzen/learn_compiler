# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/ifunc-textrel-1.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/ifunc-textrel-1.s`
Purpose: defines `selector` as GNU IFUNC resolver returning `foo`, stores resolver address in data object `ptr`, and calls through loaded `ptr`. Integration role is testing text/data relocations involving IFUNC symbols and potential textrels. Study note: the data slot references the IFUNC symbol itself, not the implementation.
