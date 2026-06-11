# Research: sources/binutils-gdb/gprof/cg_dfn.c

Source group: `group-000452-5e11807be698`
Grouped report: `Docs/researches/groups/group-000452-5e11807be698_research.md`

## `sources/binutils-gdb/gprof/cg_dfn.c`
- Purpose: depth-first numbering and cycle detection for the call graph, forming collapsed SCC-like cycle chains used by later propagation/printing.
- Important symbols/config: `DFN_Stack`, globals `dfn_stack`, `dfn_maxdepth`, `dfn_depth`, `dfn_counter`; main routine `cg_dfn`; helpers `find_cycle`, `pre_visit`, `post_visit`, `is_numbered`, `is_busy`.
- Dependencies/integration: traverses `parent->cg.children` arcs and mutates per-symbol `cg.top_order`, `cg.cyc.head`, and `cg.cyc.next`; consumed directly by `cg_arcs.c`.
- Risks/study notes: recursion depth is mirrored in a manually grown stack structure, but traversal itself is still recursive; cycle handling “gloms” linked members onto a head rather than building a separate SCC object; several failure paths call `done(1)` on structural inconsistencies.
