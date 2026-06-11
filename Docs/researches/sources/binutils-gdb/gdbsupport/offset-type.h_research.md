# Research: sources/binutils-gdb/gdbsupport/offset-type.h

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/offset-type.h`
Purpose: macro-based strong typedef system for offset-like integers with pointer-like arithmetic semantics.

Key symbols: `DEFINE_OFFSET_TYPE(TYPE, UNDERLYING)` creates `enum class` plus ADL marker `is_offset_type`; `DEFINE_OFFSET_ARITHM_OP` generates `+`, `-`, `+=`, `-=` with underlying integers; `operator+(E,E)=delete`; `operator-(E,E)` returns underlying delta.

Dependencies/integration: relies on `std::underlying_type`, `std::declval`, SFINAE via `is_offset_type` lookup.

Risks/study notes: safety comes from no implicit conversion and deleted offset+offset; all functionality is macro/ADL driven, so missing `DEFINE_OFFSET_TYPE` means operators silently do not participate.
