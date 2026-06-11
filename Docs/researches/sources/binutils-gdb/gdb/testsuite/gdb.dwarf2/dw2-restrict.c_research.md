# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-restrict.c

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-restrict.c`
- Purpose: source generator for the restrict-type testcase.
- Important symbols/configuration: `int f (char * restrict x)` returns `x[0]`; `main` calls `f("hi bob")`.
- Dependencies/integration: companion assembly captures how clang encoded the restricted pointer type.
- Risks/study notes: tiny source, but semantically enough to produce a formal parameter with `restrict` in DWARF.
