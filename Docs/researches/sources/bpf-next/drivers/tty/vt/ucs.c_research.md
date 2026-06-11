# Research: sources/bpf-next/drivers/tty/vt/ucs.c

Source group: `group-003393-1cbc52b60d4c`
Grouped report: `Docs/researches/groups/group-003393-1cbc52b60d4c_research.md`

## `sources/bpf-next/drivers/tty/vt/ucs.c`
- Purpose: runtime Unicode helper layer for VT code. Supplies width classification, combining-mark recomposition, and glyph fallback lookup from generated tables.
- Important symbols/config:
  - Interval structs `ucs_interval16` / `ucs_interval32` and binary-search helpers `cp_in_range16/32()`.
  - Width API: `ucs_is_zero_width()`, `ucs_is_double_width()`, backed by `ucs_width_table.h`.
  - Recomposition API: `struct ucs_recomposition`, `ucs_recompose()`, boundary macros from `ucs_recompose_table.h`.
  - Fallback API: page-descriptor/page-entry 2-level lookup in `ucs_get_fallback()`, backed by `ucs_fallback_table.h`.
  - `ucs_get_fallback()` special-cases fullwidth ASCII `0xFF01..0xFF5E` instead of storing them in the generated table.
- Dependencies: generated headers from the three Python scripts, `__inline_bsearch`, console map types.
- Integration role: called by `vt.c`’s Unicode write path to decide cell width, merge combining marks, and approximate unsupported glyphs.
- Risks:
  - `cp_in_range16/32()` assume non-empty tables and sorted ranges.
  - Recomposition and fallback are BMP-limited by table design.
  - Fallback lookup’s range encoding depends on adjacent-entry semantics (`RANGE_MARKER` followed by end/fallback tuple), so generator/runtime must stay in lockstep.
- Study notes: this file is compact but central to modern VT Unicode behavior; understanding it makes `vt.c`’s write path much easier.
