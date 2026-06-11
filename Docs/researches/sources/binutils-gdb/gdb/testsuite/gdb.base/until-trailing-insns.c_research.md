# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/until-trailing-insns.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/until-trailing-insns.c`
Purpose: `until` behavior with trailing instructions and assembly labels. `main` contains global asm labels for key points (`main_label`, `loop_start`, `loop_condition`, etc.), a `while (1)` loop breaking at `i >= 10`, and comment tags on each source line. Study note: explicit labels let the harness reason about instruction addresses beyond source lines.
