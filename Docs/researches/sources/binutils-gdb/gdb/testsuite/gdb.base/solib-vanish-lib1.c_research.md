# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/solib-vanish-lib1.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-vanish-lib1.c`
Purpose: first DSO in the “library file renamed away after load” test. It exports `foo(int)` that delegates to external `bar(int)`, so calling it traverses into a second DSO. Study note: cross-DSO call chain remains valid even after the on-disk file disappears.
