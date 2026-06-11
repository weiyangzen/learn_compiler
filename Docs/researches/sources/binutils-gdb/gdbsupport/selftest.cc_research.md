# Research: sources/binutils-gdb/gdbsupport/selftest.cc

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/selftest.cc`
Purpose: runtime registry and executor for GDB self-tests.

Key symbols: static `selftests_registry tests`, `lazy_generators`; `register_test`, `add_lazy_generator`, `run_verbose`, `run_tests`, `all_selftests`.

Dependencies/integration: depends on `common-exceptions.h`, `common-debug.h`, `selftest.h`; tests are ordered by `std::set` name ordering and reset state via external `reset()` after each run.

Risks/study notes: duplicate registration is fatal via `gdb_assert_not_reached`; lazy generators are executed once and then cleared, so registration timing matters.
