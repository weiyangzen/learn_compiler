# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/skip-solib-lib.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/skip-solib-lib.c`
Purpose: simple shared library for skip-solib tests. It defines `multiply` and `square`, where `square` calls `multiply`; this gives a tiny DSO call graph for step/skip behavior across library boundaries. Study note: intentionally minimal to isolate “step into solib or skip it” decisions.
