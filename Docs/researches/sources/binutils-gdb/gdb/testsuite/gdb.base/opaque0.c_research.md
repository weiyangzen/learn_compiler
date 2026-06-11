# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/opaque0.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/opaque0.c`
Uses opaque `struct foo *` without defining the struct, and calls external `getfoo`/`putfoo`. Integration role is cross-file completion of an incomplete type; risk is none because no field access occurs here.
