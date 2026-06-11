# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/complex.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/complex.c`
Purpose: verifies debugger visibility/printing of packed and unpacked structs containing GCC complex types. Key symbols/config: typedef `cf`, packed `struct x`, unpacked `struct unpacked_x`, functions `f1`-`f4` checking values via `abort()`. Dependencies/integration: GCC `__complex__` and `__attribute__((__packed__))`. Risks/study notes: normal execution only validates layout/value preservation; debugger-side interest is struct field interpretation under packing.
