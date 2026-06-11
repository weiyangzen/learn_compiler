# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-step-out-of-function-no-stmt.c

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-step-out-of-function-no-stmt.c`
- Purpose: provides source for stepping out of a function that may have no statement records.
- Important symbols/configuration: empty `foo(int x)`; `bar()` with `bar_label`; `main` labels `main_label`, `main_label_2`, `main_label_3`, calling `bar()` then `foo(10)`.
- Dependencies/integration: tests rely on compiler/debugger treatment of empty bodies and absent statement boundaries.
- Risks/study notes: `foo`’s parameter is unused and body empty, so optimized debug/line info may be sparse or missing, which is the point.
