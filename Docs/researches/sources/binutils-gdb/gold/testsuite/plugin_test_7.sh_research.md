# Research: sources/binutils-gdb/gold/testsuite/plugin_test_7.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/plugin_test_7.sh`
Purpose: plugin+GC regression oracle. It expects symbol-resolution logs for `set_x`, `fun1`, `fun2`, a GC removal message for `.text.fun2`, and absence of `fun2` from the final symbol table dump; integration is to prove unused plugin-generated/claimed code can still be garbage-collected. Risk/study: depends on a linker diagnostic string about removing unused sections.
