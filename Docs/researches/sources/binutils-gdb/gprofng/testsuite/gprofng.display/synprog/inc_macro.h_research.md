# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/inc_macro.h

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/inc_macro.h`
Defines macro `extburncpu(n)` that mutates caller-scope variables `x` and `j` to burn CPU. Its role is to inject externally defined macro work into `endcases.c`; study notes are classic macro hazards: no `do { } while (0)`, weak parenthesization, and hard dependence on caller-local identifiers.
