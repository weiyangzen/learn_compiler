# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/chained-calls.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/chained-calls.cc`
Purpose: chained-call and temporary-object testcase with multiple user types. Symbols/deps: classes `S`, `A`, `B`, `C`, union `U`, helpers like `f/g/p/q/r/makeb/getb`, and operator overloads. Role/risks/notes: covers return-by-value, large aggregates, overloaded operators, and union state; the interesting part is expression shape, not program result.
