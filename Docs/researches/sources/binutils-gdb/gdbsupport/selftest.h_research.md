# Research: sources/binutils-gdb/gdbsupport/selftest.h

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/selftest.h`
Purpose: public self-test data structures, registration API, and assertion macro.

Key symbols: `selftests::selftest`, `selftests_registry`, `selftests_range`, `all_selftests`, `register_test`, `add_lazy_generator`, `run_tests`, `reset`, `SELF_CHECK`.

Dependencies/integration: uses `array-view`, `function-view`, `iterator-range`, `std::set`, `std::vector`.

Risks/study notes: `SELF_CHECK` throws via `error(...)`; tests are name-addressable and filterable by substring, not exact match.
