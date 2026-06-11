# Research: sources/binutils-gdb/gprofng/src/gmon_cg_arcs.cc

Source group: `group-000474-394e88fc69f8`
Grouped report: `Docs/researches/groups/group-000474-394e88fc69f8_research.md`

## `sources/binutils-gdb/gprofng/src/gmon_cg_arcs.cc`
Owns the in-memory call-graph edge structure. Globals `cycle_header`, `num_cycles`, `arcs`, and `numarcs` support later graph processing; `arc_lookup` searches a parent’s child list by callee address-range containment, and `arc_add` either increments an existing arc or allocates/link-prepends a new `Arc`, also appending non-recursive arcs into the global `arcs` array. Dependencies are `Sym`, `Arc`, and allocator helpers; the main risk is that containment-based matching can merge edges unexpectedly if symbol ranges overlap or are coarse.
