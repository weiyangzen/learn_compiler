# Research: sources/binutils-gdb/gprof/cg_arcs.h

Source group: `group-000452-5e11807be698`
Grouped report: `Docs/researches/groups/group-000452-5e11807be698_research.md`

## `sources/binutils-gdb/gprof/cg_arcs.h`
- Purpose: defines the `Arc` type and exposes global graph-analysis state.
- Important symbols/config: `struct arc` fields for parent/child links, counts, propagated times, adjacency links, and `has_been_placed`; exports `arc_add`, `arc_lookup`, `cg_assemble`, `arcs`, `numarcs`, `cycle_header`, `num_cycles`.
- Dependencies/integration: central ABI between graph construction, DFS/cycle logic, and printers/orderers.
- Risks/study notes: heavy use of shared mutable fields means call-graph passes are stateful and order-dependent; `has_been_placed` is reused later by ordering heuristics, not just graph assembly.
