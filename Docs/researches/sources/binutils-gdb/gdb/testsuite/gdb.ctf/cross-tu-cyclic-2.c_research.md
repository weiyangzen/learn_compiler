# Research: sources/binutils-gdb/gdb/testsuite/gdb.ctf/cross-tu-cyclic-2.c

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.ctf/cross-tu-cyclic-2.c`
Purpose: extends the cross-TU cycle with a third type `struct C`. `struct A` references incomplete `B` and `C`, `struct C` references `B`, and `used` statics keep both `A` and `C` in the object. Integration role is multi-unit stitching of incomplete types.
