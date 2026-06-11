# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/mb-inline.h

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/mb-inline.h`
Purpose: shared header creating duplicate static-function definitions across TUs. Symbols/deps: static `foo(int)` and `multi_line_foo(int)` with breakpoint comments, plus `afn`/`bfn` declarations. Role/risks/notes: the functions are not truly `inline`, but the effect is multiple same-file:line locations.
