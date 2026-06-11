# Research: sources/binutils-gdb/gdb/testsuite/gdb.trace/trace-unavailable.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/trace-unavailable.c`
Purpose: simple target for unavailable-variable/stack-data inspection. Important symbols: `bar(int j, char *s)` with local `array`, `foo`, `marker`. Dependencies/role: `bar` creates locals that can become unavailable by the time later trace inspection happens. Risks/study notes: `s` is uninitialized in `main` before being passed, but the code never dereferences it.
