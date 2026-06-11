# Research: sources/binutils-gdb/gprof/source.h

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/source.h`
Purpose: public source-file descriptor and annotation API.

Important symbols: `Source_File` fields for filename, call count, per-line storage, plus global source options/search state and lookup/annotation prototypes.

Dependencies/integration: used by symbol parsing, line-granularity reporting, and annotated-source generation.

Risks/study notes: `line` is intentionally usage-dependent `void **`, so ownership and layout are defined elsewhere.
