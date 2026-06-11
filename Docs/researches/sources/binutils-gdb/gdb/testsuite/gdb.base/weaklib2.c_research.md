# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/weaklib2.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/weaklib2.c`
Defines `foo()` calling `bar()`, plus a strong `bar()` printing `"bar in u2"`. Used with `weaklib1.c`, it creates an override scenario where the strong definition should win. Integration role is symbol binding/debug lookup across weak and strong functions.
