# Research: sources/binutils-gdb/gprof/call_graph.c

Source group: `group-000452-5e11807be698`
Grouped report: `Docs/researches/groups/group-000452-5e11807be698_research.md`

## `sources/binutils-gdb/gprof/call_graph.c`
- Purpose: reads/writes dynamic call-graph arc records and turns sampled caller/callee PCs into `Arc` updates.
- Important symbols/config: `cg_tally`, `cg_read_rec`, `cg_write_arcs`; `cg_tally` normalizes child symbols back to a function entry when line-granularity symbols are present.
- Dependencies/integration: depends on `sym_lookup`, `get_symtab`, `arc_add`, `gmon_io_*`, `GMON_TAG_CG_ARC`, and inclusion/exclusion arc filters via `sym_ids.h`.
- Risks/study notes: arcs are discarded if either endpoint PC does not resolve to a symbol; child backtracking assumes function-entry symbols precede line symbols in `Sym_Table`; serialized arc counts are written as 32-bit values.
