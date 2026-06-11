# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-step-between-different-inline-functions.c

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-step-between-different-inline-functions.c`
- Purpose: provides a single function body with many labeled points and a forced computed goto so custom DWARF can map different address ranges to different inlined functions.
- Important symbols/configuration: macro `LABEL(N)` emits `foo_label_N`; `volatile int global_var`; `foo` exports `foo_label`, increments the global between labels, and jumps to `foo_label_6` via GCC’s `goto *`; `main` calls `foo`.
- Dependencies/integration: the `#if 0` block preserves source lines for fake `bar`/`baz`/`foo` inline mapping in generated debug data.
- Risks/study notes: depends on GNU computed-goto extension and stable label addresses; source-visible control flow intentionally diverges from the future logical inline call stack.
