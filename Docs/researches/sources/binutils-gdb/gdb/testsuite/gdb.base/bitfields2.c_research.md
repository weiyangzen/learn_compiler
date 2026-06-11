# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/bitfields2.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bitfields2.c`
Purpose: bitfield testcase for large `long long`-based fields. Important type is `struct fields` with 15/33/16-bit signed and unsigned members; study note is the file intentionally requires `long long` support and uses `tester()` repeatedly to give stable breakpoint opportunities.
