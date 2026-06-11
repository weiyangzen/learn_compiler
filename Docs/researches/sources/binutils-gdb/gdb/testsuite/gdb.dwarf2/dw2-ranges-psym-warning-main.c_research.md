# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-ranges-psym-warning-main.c

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-ranges-psym-warning-main.c`
- Purpose: main executable half for partial-symbol/range warning tests.
- Important symbols/configuration: external `foo(void)`; label `main_label`; `main` just calls `foo`.
- Dependencies/integration: pairs with `dw2-ranges-psym-warning.c`; actual test interest is in debug/range metadata across the two objects.
- Risks/study notes: no intrinsic complexity; purely a driver.
