# Research: sources/binutils-gdb/gprofng/src/gmon_call_graph.cc

Source group: `group-000474-394e88fc69f8`
Grouped report: `Docs/researches/groups/group-000474-394e88fc69f8_research.md`

## `sources/binutils-gdb/gprofng/src/gmon_call_graph.cc`
Builds call-graph arc tallies from gmon arc records. `cg_read_rec` reads `(from_pc, self_pc, count)` and `cg_tally` maps them to `Sym` objects, backing the callee up to the nearest function symbol when line-level symbols are present, then increments `child->ncalls` and delegates edge creation to `arc_add`. It integrates the raw gmon parser with the symbol table and arc store; study focus should be the line-symbol normalization logic and the fact that unresolved endpoints are simply ignored.
