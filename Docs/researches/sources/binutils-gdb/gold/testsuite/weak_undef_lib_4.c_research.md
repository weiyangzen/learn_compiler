# Research: sources/binutils-gdb/gold/testsuite/weak_undef_lib_4.c

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/weak_undef_lib_4.c`
- Purpose: DSO-side test that non-default weak undefined hidden/protected symbols resolve to `0` at runtime.
- Symbols/config: weak hidden `undefined`, weak protected `protected`, exported `foo()` aborts if either address is non-null. Integration: paired with `weak_undef_test_4.c`. Risk/study: directly targets recently added corner-case semantics for non-default weak undefs in DSOs.
