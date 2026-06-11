# Research: sources/binutils-gdb/gprofng/src/cg_arcs.h

Source group: `group-000472-8c8043b32979`
Grouped report: `Docs/researches/groups/group-000472-8c8043b32979_research.md`

## `sources/binutils-gdb/gprofng/src/cg_arcs.h`
- Purpose: declares the core call-graph arc structure and global arc storage used by graph construction.
- Important symbols/config: `Arc` links `parent`/`child` `Sym` nodes, traversal count, inherited time, child time, adjacency pointers, and placement state; globals `arcs`, `numarcs`, `num_cycles`, and `cycle_header` expose graph-wide state.
- Dependencies/integration: depends on a `Sym` type defined elsewhere; this is classic gprof call-graph infrastructure rather than the newer gprofng table layer.
- Risks/study notes: global mutable graph state implies non-reentrant behavior; adjacency is pointer-linked and likely sensitive to allocation order/lifetime.
