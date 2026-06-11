# Research: sources/binutils-gdb/gdb/testsuite/gdb.ctf/cross-tu-cyclic-4.c

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.ctf/cross-tu-cyclic-4.c`
Purpose: completing/conflicting partner for the prior file. It defines both `struct A` and `struct B`, but `conflicty` is now `struct B*` rather than `struct A*`. Integration role is testing cross-TU name/type conflict handling in CTF.
