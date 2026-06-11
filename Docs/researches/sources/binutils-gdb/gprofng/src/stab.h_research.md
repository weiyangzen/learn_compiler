# Research: sources/binutils-gdb/gprofng/src/stab.h

Source group: `group-000476-b85bd1f9610c`
Grouped report: `Docs/researches/groups/group-000476-b85bd1f9610c_research.md`

## `sources/binutils-gdb/gprofng/src/stab.h`
- Purpose: constants and struct definitions for stabs debug symbols, including analyzer-specific extensions.
- Important symbols/config: `struct stab`, stab record types (`N_FUN`, `N_SO`, `N_SLINE`, etc.), analyzer extensions (`N_CPROF`, `N_BROWS`), code-tag markers, `N_SO_*` language tags, floating-point encoding tags.
- Dependencies: none in this header; intended to supplement `<a.out.h>` semantics for ELF-hosted stab processing.
- Integration role: shared reference for symbol/debug parsers that need to decode stabs metadata and analyzer-specific annotations.
- Risks: dense macro namespace with many magic values; consumers must interpret `n_desc`/`n_other` context-sensitively.
- Study notes: the header is declarative only, but it documents binary/debug-info expectations that affect source mapping and cache-profile annotations.
