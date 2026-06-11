# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/align.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/align.s`
Tiny data-layout test that applies `.align 256` before a single `.byte -1`. It verifies IA-64 GAS alignment handling in `.data`, with no instruction semantics involved. Risk is negligible but useful for section-padding regressions.
