# Research: sources/binutils-gdb/gdbsupport/selftest.m4

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/selftest.m4`
Purpose: autoconf option handling for enabling compiled-in self/unit tests.

Key symbols: macro `GDB_AC_SELFTEST(ACTION-IF-ENABLED)`, `--enable-unit-tests`, `GDB_SELF_TEST`.

Dependencies/integration: default follows `$development` set by `GDB_AC_COMMON`; runs caller-supplied action if enabled.

Risks/study notes: build-time policy, not runtime; validates `$development` is exactly `true`/`false`.
