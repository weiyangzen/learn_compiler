# Research: sources/binutils-gdb/gold/testsuite/ifuncmain7.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/ifuncmain7.c`
Purpose: local-symbol IFUNC test. It defines a static IFUNC exported as `foo`, stores it in global `foo_ptr`, and returns it via `get_foo_p`/`get_foo`; integration is to ensure local STT_GNU_IFUNC symbols work for direct calls and function-pointer equality. Risk/study: `__attribute__((used))` prevents the static resolver from being dropped.
