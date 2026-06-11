# Research: sources/binutils-gdb/gprof/testsuite/tst-gmon.c

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/testsuite/tst-gmon.c`
Purpose: minimal deterministic profiled program used by tests.

Important symbols: weak functions `f1`, `f2`, `f3`; `f2` calls `f1` and blocks tail-call optimization with empty asm; `f3(1000)` calls `f1` and `f2` in a loop; `main` lives in `.text.main` to exercise non-default text-section placement.

Dependencies/integration: built with `-pg -g -fno-omit-frame-pointer` to generate predictable `gmon.out` and line info.

Risks/study notes: expected counts rely on optimizer behavior staying within documented constraints.
