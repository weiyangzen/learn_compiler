# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/infoline.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/infoline.c`
Tiny line-mapping test where `twice(int i)` intentionally places return type, prototype, and opening brace on one source line marked `THIS LINE`. Integration role is validating that GDB associates the function prologue with the correct line; risk is only compiler line-table quirks.
