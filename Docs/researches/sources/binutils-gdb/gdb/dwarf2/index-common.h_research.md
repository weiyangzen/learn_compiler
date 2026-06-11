# Research: sources/binutils-gdb/gdb/dwarf2/index-common.h

Source group: `group-000298-7fb4471b2dcb`
Grouped report: `Docs/researches/groups/group-000298-7fb4471b2dcb_research.md`

## `sources/binutils-gdb/gdb/dwarf2/index-common.h`
- Purpose: shared constants and function declarations for DWARF/GDB index handling.
- Important symbols/configuration:
  - File suffixes: `INDEX4_SUFFIX` (`.gdb-index`), `INDEX5_SUFFIX` (`.debug_names`), `DEBUG_STR_SUFFIX` (`.debug_str`).
  - `offset_type = uint32_t`: all index offsets are fixed 32-bit, architecture-independent.
  - Hash declarations for mapped index strings and DWARF-5 DJB hashing.
- Dependencies: `hashtab.h`.
- Integration role: centralizes format-level constants used by cache lookup, index writing, and presumably readers.
- Risks:
  - `offset_type` hard-limits `.gdb-index` size; downstream writers must detect overflow explicitly.
- Study notes: the comment makes format compatibility the reason hashing cannot simply reuse generic symbol hash helpers.
