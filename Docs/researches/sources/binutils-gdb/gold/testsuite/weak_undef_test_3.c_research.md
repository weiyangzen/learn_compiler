# Research: sources/binutils-gdb/gold/testsuite/weak_undef_test_3.c

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/weak_undef_test_3.c`
- Purpose: PIE test ensuring hidden/protected weak undefined symbols resolve to `0` at runtime.
- Symbols/config: weak hidden `undefined`, weak protected `protected`, `abort()` if either address is non-null. Integration: executable analogue of DSO test. Risk/study: focuses on address semantics in PIE specifically.
