# Research: sources/binutils-gdb/gdb/testsuite/gdb.opt/inline-bt.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/inline-bt.c`
Backtrace-oriented inline test. Globals `x`, `y`, `z`, `result`, inline `func1/func2/return_one`, and out-of-line `not_inline_func` cooperate so `main` contains mixed inline and non-inline frames, including a deliberate inline call on a line that also has a non-statement line-table entry. Depends on `attributes.h`. Study note: comments explain GCC-version-specific tricks to prevent total optimization away of `return_one`.
