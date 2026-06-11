# Research: sources/binutils-gdb/gprof/cg_arcs.c

Source group: `group-000452-5e11807be698`
Grouped report: `Docs/researches/groups/group-000452-5e11807be698_research.md`

## `sources/binutils-gdb/gprof/cg_arcs.c`
- Purpose: core call-graph data-structure and analysis engine: arc creation, cycle collapsing, topological ordering, flag/time propagation, and final ranking for printing.
- Important symbols/config: globals `cycle_header`, `num_cycles`, `arcs`, `numarcs`; key routines `arc_lookup`, `arc_add`, `cg_assemble`, plus internal passes `cycle_link`, `cycle_time`, `propagate_flags`, `propagate_time`, comparators `cmp_topo`/`cmp_total`.
- Dependencies/integration: consumes `Sym`/`Arc` graph fields, `cg_dfn` numbering, output state `print_time`, filter lists `syms[INCL_*/EXCL_*]`, and architecture hook `find_call` when `ignore_direct_calls` is active.
- Risks/study notes: `arc_lookup` matches by child address range, not strict symbol identity, so overlapping/nested symbols matter; `cg_assemble` mutates `ncalls` for self-recursion and populates cycle headers as synthetic symbols; correctness depends on symbol table ordering and valid `end_addr` coverage.
