# Research: sources/binutils-gdb/gdb/linespec.h

Source group: `group-000323-40f0ad0e6081`
Grouped report: `Docs/researches/groups/group-000323-40f0ad0e6081_research.md`

## `sources/binutils-gdb/gdb/linespec.h`
- Purpose: public interface for the linespec subsystem: decode APIs, completion APIs, keyword helpers, and result container types.
- Important symbols: `decode_line_flags`, `linespec_sals`, `linespec_result`, `decode_line_1`, `decode_line_full`, `decode_line_with_current_source`, `decode_line_with_last_displayed`, `linespec_complete`, `linespec_complete_function`, `linespec_complete_label`, `linespec_expression_to_pc`.
- Configuration semantics: `DECODE_LINE_FUNFIRSTLINE` requests first executable line within functions; `DECODE_LINE_LIST_MODE` changes `FILE:LINE` handling to favor listing behavior over fully expanded breakpoint placement. `linespec_result::pre_expanded` distinguishes “one logical spec with many locations” from per-location expansion.
- Dependencies/integration: depends on `location.h` types such as `location_spec_up`, `symtab_and_line`, `line_offset`, and completion/language types referenced by function signatures. Consumers include breakpoint, list, and other command paths needing parsed source locations.
- Risks/study notes: semantics are richer than the small surface suggests, especially `decode_line_full` selection/filter behavior and ownership of `canonical`. This header is a good map before diving into `linespec.c`.
