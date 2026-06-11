# Research: sources/binutils-gdb/gold/testsuite/plugin_test_defsym.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/plugin_test_defsym.c`
Purpose: source for testing plugin interaction with `--defsym`/regular symbol resolution. It defines `foo()` and calls external `bar()` from `main`; integration is to produce a case where `bar` is preempted/defined elsewhere while `foo` remains prevailing regular. Study note: runtime result is unimportant.
