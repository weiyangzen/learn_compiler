# Research: sources/binutils-gdb/gprofng/src/call_graph.h

Source group: `group-000472-8c8043b32979`
Grouped report: `Docs/researches/groups/group-000472-8c8043b32979_research.md`

## `sources/binutils-gdb/gprofng/src/call_graph.h`
- Purpose: declares APIs for call-graph tallying and on-disk arc-record reading.
- Important symbols/config: `cg_tally()` records an arc by caller/callee/count/source context; `cg_read_rec()` reads one call-graph record from a file for later aggregation.
- Dependencies/integration: uses `bfd_vma` and `FILE *`, so it sits close to classic binutils/gprof address-level call-graph processing.
- Risks/study notes: no ownership or error contract is visible; the filename parameter exists only for diagnostics.
