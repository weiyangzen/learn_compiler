# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/consecutive-reverse.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/consecutive-reverse.c`
Tests stepping/breakpoints when a single source line (`foo`’s return expression) likely maps to consecutive instructions. Global array `a[7]` prevents full constant folding; study note is line-table granularity versus instruction stepping.
