# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/pendshr2.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/pendshr2.c`
Second shared-library companion exposing `pendfunc2` and `pendfunc3` as empty callable symbols. It exists purely so breakpoints can resolve after `dlopen`/`dlsym`. No dependencies. Study note: intentionally empty bodies keep symbol visibility without behavioral noise.
