# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/nested-subp1.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/nested-subp1.c`
GNU nested-function test where `foo` defines nested `nested(int i2)` capturing parent parameter `i1`. Integration role is reading local and non-local variables through static links in the simplest nested-subprogram case; risk is reliance on GNU C nested-function extensions.
