# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-ranges-psym.c

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-ranges-psym.c`
- Purpose: similar to the warning variant, but `foo_low` is only conditionally reachable.
- Important symbols/configuration: `volatile int e`; functions `baz`, `foo_low`, `bar`, `foo`; labels for each stage.
- Dependencies/integration: supports tests of partial symbols and range handling when a single logical function may have split or cold-like regions.
- Risks/study notes: because `e` is volatile, the conditional call to `foo_low` should remain in generated code, which is important for keeping the alternate range alive.
