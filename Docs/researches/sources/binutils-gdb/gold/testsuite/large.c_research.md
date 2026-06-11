# Research: sources/binutils-gdb/gold/testsuite/large.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/large.c`
Purpose: tests handling and ordering of large data symbols. It defines small and very large globals across BSS, writable, and const data, then asserts both values and relative addresses in `main`; integration is runtime validation of gold’s large-section placement logic. Risk/study: uses raw pointer ordering assumptions that are meaningful only within the linked image layout being tested.
