# Research: sources/binutils-gdb/gold/testsuite/ifuncmod3.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/ifuncmod3.c`
Purpose: `dlopen`-target shared object. It includes `ifuncmod1.c` and adds definitions for `ret_foo`, `ret_foo_hidden`, and `ret_foo_protected`; integration is to make those state variables visible via `dlsym` in `ifuncmain3.c`. Risk/study: inclusion means all IFUNC provider logic is identical to `ifuncmod1.c`.
