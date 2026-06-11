# Research: sources/binutils-gdb/gdb/source-cache.h

Source group: `group-000355-1d214519c121`
Grouped report: `Docs/researches/groups/group-000355-1d214519c121_research.md`

## `sources/binutils-gdb/gdb/source-cache.h`

- Purpose: declaration of the source-text cache abstraction.
- Important symbols/configuration:
  - `source_cache` public API: `get_line_charpos`, `get_source_lines`, `clear`.
  - Internal caches:
    - `m_source_map`: bounded cache of `source_text { fullname, contents, styled }`.
    - `m_offset_cache`: filename -> vector of line-start offsets.
    - `m_no_styling_files`: files where styling previously failed.
  - Global instance declaration `g_source_cache`.
- Dependencies:
  - Unordered map/set helpers and `symtab`.
- Integration role:
  - Public façade consumed by source-display code while hiding styling/cache internals.
- Risks:
  - Offset pointers returned by `get_line_charpos` are not stable across subsequent cache operations.
  - Header comment explicitly notes mixed responsibilities: text cache is bounded, offset cache is not.
- Study notes:
  - This header is useful for understanding cache ownership and API contracts without the optional `srchilite` details from the implementation.
