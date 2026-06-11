# Research: sources/binutils-gdb/gdb/xcoffread.h

Source group: `group-000403-a0674f51b788`
Grouped report: `Docs/researches/groups/group-000403-a0674f51b788_research.md`

## `sources/binutils-gdb/gdb/xcoffread.h`
- Purpose: public declarations for XCOFF reader helper queries.
- Important symbols: `xcoff_get_toc_offset` and `xcoff_get_n_import_files`.
- Dependencies/integration: consumed by AIX/XCOFF-aware code needing TOC anchor or loader import counts.
- Risks: semantics depend on prior `xcoff_symfile_read`/objfile initialization.
- Study notes: contract-only header.
