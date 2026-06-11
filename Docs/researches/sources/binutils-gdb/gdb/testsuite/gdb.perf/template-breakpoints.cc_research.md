# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/template-breakpoints.cc

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/template-breakpoints.cc`
C++ template-expansion workload for breakpoint setting. Recursive `FirstDimension`/`SecondDimension`/`ThirdDimension` templates instantiate many copies, with the breakpoint-sensitive line inside `ThirdDimension<...,0,VAL>::value()`. Depends on `EXPANSION_DEPTH` macro and `<iostream>`. Risk/study: line number stability is explicitly critical.
