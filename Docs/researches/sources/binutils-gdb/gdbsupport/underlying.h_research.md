# Research: sources/binutils-gdb/gdbsupport/underlying.h

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/underlying.h`
Purpose: simple helper to convert enum values to underlying integral type.

Key symbols: `to_underlying(E val)`.

Dependencies/integration: lightweight replacement for C++23 `std::to_underlying`.

Risks/study notes: assumes `E` is an enum because it unconditionally uses `std::underlying_type<E>::type`.
