# Research: sources/binutils-gdb/gold/testsuite/weak_undef_test_4.c

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/weak_undef_test_4.c`
- Purpose: simple executable calling `foo()` from `weak_undef_lib_4.c`.
- Symbols/config: one extern and `main`. Integration: runtime harness for non-default weak-undef-in-DSO test. Risk/study: all logic lives in the DSO.
