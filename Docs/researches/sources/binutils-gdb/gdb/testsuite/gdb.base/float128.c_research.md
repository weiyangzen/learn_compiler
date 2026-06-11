# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/float128.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/float128.c`
Purpose: tests `long double` and `__float128` variable handling, including a largest IEEE-128 constant. Key symbols/config: globals `ld`, `f128`, `large128`, assignments in `main`. Dependencies/integration: compiler support for `__float128` and `q` suffix literals. Risks/study notes: availability is target/toolchain specific.
