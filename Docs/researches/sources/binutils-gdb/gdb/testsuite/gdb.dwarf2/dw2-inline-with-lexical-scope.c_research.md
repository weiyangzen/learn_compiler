# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-inline-with-lexical-scope.c

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-inline-with-lexical-scope.c`
This file defines always-inline `func()` containing a nested lexical block with locals `num` and `value`, plus labels `scope_label1`, `breakpoint_label`, and `scope_label2`. It integrates as a regression for inline frames that also carry lexical scopes and inner locals. Important symbols are globals `global_num`/`global_value`, the `ATTR` macro, and `main` calling `func`. Study note: the crucial behavior is visibility/lifetime of block locals inside an inline instance, not the trivial assignments.
