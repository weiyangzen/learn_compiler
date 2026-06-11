# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/gotplt1.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/gotplt1.s`
Purpose: creates an absolute immediate reference to `foo@GOTPLT` in `_start`. Integration role is checking GOTPLT relocation handling in non-PC-relative form. Risk/study note: there is no runtime behavior beyond materializing the relocation.
