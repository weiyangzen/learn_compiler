# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/gm-pervasive-typedef.cc

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/gm-pervasive-typedef.cc`
Source half of a pervasive-typedef perf test. It defines `use_of_my_int`, `call_use_my_int_1`, and `call_use_my_int`, all routing through typedef `my_int` and static inline `use_my_int`. Depends on `gm-pervasive-typedef.h`. Study focus is debugger type printing where the typedef appears pervasively.
