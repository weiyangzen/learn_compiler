# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/nofield.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/nofield.c`
Defines empty `struct empty`, empty `union empty_union`, and `struct not_empty` holding pointers to them. Integration role is testing how GDB handles empty aggregate types and pointers thereto; risk is compiler extension dependence for empty structs in C.
