# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/finish-reverse.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/finish-reverse.c`
Broader reverse-return test covering many scalar return types (`char` through `double`) plus a union `testval` used to detect truncation and preserve interesting bit patterns. Breakpoint comments mark each call site; risk is ABI- and floating-point-format sensitivity, which the NaN-avoidance comments explicitly address.
