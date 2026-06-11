# Research: sources/binutils-gdb/gold/testsuite/incr_comdat_test_2_v1.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/incr_comdat_test_2_v1.cc`
Purpose: version 1 of the incremental-update companion object. It duplicates template `GetMax` and class `A::sum`, and `foo()` returns `GetMax<int>(10, a.sum(8))`; integration is baseline content for later hot-swap relinks. Study note: repeated definitions intentionally exercise comdat de-duplication.
