# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-ranges-psym-warning.c

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-ranges-psym-warning.c`
- Purpose: helper object providing `foo`, `foo_low`, `bar`, `baz` for psymtab/range-warning scenarios.
- Important symbols/configuration: labels for each function and mid-function points; `foo` always calls `bar` then `foo_low`.
- Dependencies/integration: intended to be combined with altered DWARF ranges, probably to force suspicious psym range relationships.
- Risks/study notes: unlike `dw2-ranges-psym.c`, there is no `volatile` condition, so both call paths always exist in the object code.
