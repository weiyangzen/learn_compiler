# Research: sources/binutils-gdb/gold/testsuite/weak_as_needed_a.c

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/weak_as_needed_a.c`
- Purpose: consumer defining `foo()` which weak-calls `bar()` and strong-calls `t4()`.
- Symbols/config: weak extern `bar`, strong extern `t4`. Integration: forces eventual retention of library `c` while `b` may be dropped. Risk/study: call to weak symbol is unconditional in source; runtime assumes linker/dynamic loader rules handle it.
