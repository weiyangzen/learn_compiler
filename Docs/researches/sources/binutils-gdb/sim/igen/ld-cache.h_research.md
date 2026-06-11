# Research: sources/binutils-gdb/sim/igen/ld-cache.h

Source group: `group-000617-55aa1132e5f6`
Grouped report: `Docs/researches/groups/group-000617-55aa1132e5f6_research.md`

## `sources/binutils-gdb/sim/igen/ld-cache.h`
- Purpose: documents and declares the legacy cache-table loader.
- Important symbols: `load_cache_table`.
- Dependencies/config: comments define semantics of `scratch`, `cache`, and `compute` entries and explain how extraction expressions map source fields to cached/derived values.
- Integration role: acts as the format reference for standalone cache files.
- Risks/study notes: comments make clear this path is for backward compatibility only; primary cache handling also exists inline in instruction tables.
