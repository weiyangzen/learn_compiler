# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/break-include.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/break-include.c`
Purpose: breakpoint-on-function-line testcase where the first executable statement comes from an included file. Important symbol is `next(int)` with `#include "break-include.inc"` at the start of the body; the key study point is that GDB should skip the prologue and report the include-file line, not the function declaration line.
