# Research: sources/binutils-gdb/gprof/cg_dfn.h

Source group: `group-000452-5e11807be698`
Grouped report: `Docs/researches/groups/group-000452-5e11807be698_research.md`

## `sources/binutils-gdb/gprof/cg_dfn.h`
- Purpose: header for DFS numbering constants and entry point.
- Important symbols/config: `DFN_BUSY`, `DFN_NAN`, and `cg_dfn(Sym *root)`.
- Dependencies/integration: small but foundational contract used by `cg_arcs.c`.
- Risks/study notes: numbering scheme is sentinel-based (`0`/`-1`), so any consumer must preserve those meanings.
