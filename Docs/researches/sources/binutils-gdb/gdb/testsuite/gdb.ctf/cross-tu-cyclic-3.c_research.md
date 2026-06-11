# Research: sources/binutils-gdb/gdb/testsuite/gdb.ctf/cross-tu-cyclic-3.c

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.ctf/cross-tu-cyclic-3.c`
Purpose: conflict variant for cross-TU cycles. It defines `struct A { struct B *foo; }` without defining `B`, then declares `a` and `conflicty` as `struct A*`. Study note: paired with the next file, the conflicting symbol name/type association is likely what the harness checks.
