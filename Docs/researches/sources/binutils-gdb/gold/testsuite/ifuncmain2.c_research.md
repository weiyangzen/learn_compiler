# Research: sources/binutils-gdb/gold/testsuite/ifuncmain2.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/ifuncmain2.c`
Purpose: minimal runtime for the three-definition IFUNC dependency test. It just calls `foo1()` and expects `-1`; integration is to validate selected resolver target after multi-definition link resolution. Study note: all interesting complexity lives in the provider object.
