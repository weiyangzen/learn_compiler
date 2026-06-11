# Research: sources/binutils-gdb/gdb/inferior-iter.h

Source group: `group-000321-3ad6c18155d8`
Grouped report: `Docs/researches/groups/group-000321-3ad6c18155d8_research.md`

## `sources/binutils-gdb/gdb/inferior-iter.h`
Purpose: lightweight iterator/range adapters over the global inferior list, including filtered and deletion-safe variants for range-for usage.

Important symbols/configuration:
- `all_inferiors_iterator` walks the intrusive inferior list, optionally filtered by `process_stratum_target *m_proc_target`.
- `exited_inferior_filter` treats `pid != 0` as “non-exited”.
- Type aliases:
  - `all_inferiors_range`
  - `all_non_exited_inferiors_iterator` / `_range`
  - `all_inferiors_safe_iterator` / `_safe_range`

Dependencies/integration:
- Built on `intrusive_list<inferior>`, `filtered_iterator`, and `basic_safe_iterator`.
- Included by `inferior.h` after `inferior` is defined, then wrapped by `all_inferiors()`, `all_non_exited_inferiors()`, `all_inferiors_safe()` helpers.

Risks:
- “Exited” is encoded only as `pid == 0`; callers must understand that lifecycle convention.
- `operator!=` compares only underlying intrusive iterators; correct because default-constructed end iterator is the sentinel pattern used here.
- Safe iteration protects deletion of the current inferior, not arbitrary concurrent mutation semantics.

Study notes:
- This header is infrastructure, but it explains many idioms in `inferior.c`/`inflow.c`, especially `for (inferior *inf : all_inferiors())`.
- The optional process-target filter is a key detail for per-connection enumeration.
