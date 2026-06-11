# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-unexpected-entry-pc.c

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-unexpected-entry-pc.c`
- Purpose: produces a function with many exact labels and no optimizer-elided path splits, for tests around surprising function entry PCs.
- Important symbols/configuration: `volatile int global_var`; `foo` exports `foo_label` and `foo_0`..`foo_7`, incrementing the global between them; `main` calls `foo`.
- Dependencies/integration: comments say `foo_label` must be the first thing in `foo` so generated debug can treat it as the function start.
- Risks/study notes: the source is linear; any “unexpected entry PC” effect comes from custom line/range metadata built on these labels.
