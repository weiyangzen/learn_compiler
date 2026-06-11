# Research: sources/binutils-gdb/gdb/testsuite/gdb.modula2/max-depth.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.modula2/max-depth.c`
C helper for Modula-2 max-print-depth/value rendering tests. Nested structs `S1`/`S2`/`S3` create a three-level aggregate, and `main` fills `str`, `a`, and `b` before the marked return. Depends on `memcpy`. Study point is debugger traversal depth through mixed string and nested-struct fields.
