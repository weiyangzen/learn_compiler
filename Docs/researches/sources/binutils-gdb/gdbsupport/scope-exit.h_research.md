# Research: sources/binutils-gdb/gdbsupport/scope-exit.h

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/scope-exit.h`
Purpose: generic RAII scope guard with optional cancellation and a macro shorthand.

Key symbols: `scope_exit_base<POLICY>`, `detail::scope_exit_policy<EF>`, `make_scope_exit`, `SCOPE_EXIT`, helper `scope_exit_lhs` and `operator+`.

Dependencies/integration: uses `preprocessor.h` for unique variable names and `traits`-style SFINAE via `gdb::Requires`.

Risks/study notes: policy constructor calls `f()` if storing the exit function throws, matching proposal semantics; `SCOPE_EXIT` captures by reference, so later mutation of locals affects cleanup behavior.
