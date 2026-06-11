# Research: sources/bpf-next/fs/unicode/Kconfig

Source group: `group-003681-2fdc2d5d398c`
Grouped report: `Docs/researches/groups/group-003681-2fdc2d5d398c_research.md`

## `sources/bpf-next/fs/unicode/Kconfig`
Purpose: Kconfig entries for the Unicode normalization subsystem and its KUnit tests.

Important symbols/configuration:
- `CONFIG_UNICODE`: tristate core support for UTF-8 normalization and casefolding.
- `CONFIG_UNICODE_NORMALIZATION_KUNIT_TEST`: tristate test target, depends on `UNICODE && KUNIT`, defaults with `KUNIT_ALL_TESTS`.

Dependencies:
- Kernel Kconfig system; runtime/test build gating only.

Integration role:
- Controls whether the normalization core, generated data table module, and tests are built.

Risks:
- As a tristate, the data table may be a module, so runtime symbol loading paths in the code must handle load/unload correctly.

Study notes:
- This config is paired directly with `fs/unicode/Makefile` and `utf8-core.c`’s `symbol_request()` behavior.
