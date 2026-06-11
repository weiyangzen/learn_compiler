# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-condbreak-throw.cc

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-condbreak-throw.cc`
C++ analogue of the prior test: `cond_throw()` throws, `foo()` increments `global_counter`, and `main` calls `foo`. It exists so MI can validate conditional-breakpoint behavior when expression evaluation throws rather than crashes.
