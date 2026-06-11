# Research: sources/binutils-gdb/gprof/call_graph.h

Source group: `group-000452-5e11807be698`
Grouped report: `Docs/researches/groups/group-000452-5e11807be698_research.md`

## `sources/binutils-gdb/gprof/call_graph.h`
- Purpose: small public header for call-graph record ingestion/emission and tallying.
- Important symbols/config: declares `cg_tally`, `cg_read_rec`, `cg_write_arcs`.
- Dependencies/integration: used by call-graph construction and likely higher-level driver code; depends on `bfd_vma` and `FILE` being in scope.
- Risks/study notes: interface is intentionally narrow; all richer graph state lives in `cg_arcs.*` and symbol structures elsewhere.
