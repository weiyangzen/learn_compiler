# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/jump_multiple_objfiles-foo.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/jump_multiple_objfiles-foo.c`
Defines external `foo(int)` calling header-static `bar(int)` from `jump_multiple_objfiles.h`. Integration role is creating one object file that contains a separate copy of static inline-ish header code for multi-objfile `jump` resolution.
