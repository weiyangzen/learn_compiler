# Research: sources/binutils-gdb/ld/testsuite/ld-scripts/cross1.c

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-scripts/cross1.c`
Purpose: C input that calls external `foo()` from `func()`. Integration role: used in cross-reference or section-isolation linker-script tests where call edges matter. Risk: the object’s exact sectioning depends on the compiler, but only the visible call dependency is certain.
