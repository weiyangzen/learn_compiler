# Research: sources/binutils-gdb/gold/testsuite/ifuncmain5.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/ifuncmain5.c`
Purpose: tests IFUNC use only via dynamic function-pointer getters, without direct call sites. Important symbols are `get_foo`, `get_foo_protected`, and external `foo`/`foo_protected`; integration is to ensure returned pointers call through correctly to resolver results. Study note: `noinline` again preserves clear call boundaries.
