# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/vla-stub-define.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/vla-stub-define.c`
Defines the previously incomplete `struct dynamic_struct` with a zero-length array member `dynamic_field[0]`, plus a global instance. Its only role is to provide the completing definition for tests that compare stub/incomplete and complete aggregate types across translation units. Risk is ABI/compiler-extension sensitivity because zero-length arrays are non-standard GNU-style layout.
