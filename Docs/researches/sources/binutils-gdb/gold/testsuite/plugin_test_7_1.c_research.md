# Research: sources/binutils-gdb/gold/testsuite/plugin_test_7_1.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/plugin_test_7_1.c`
Purpose: first source for the plugin+GC scenario. It defines `set_x`, static state `x` when not under `LTO`, and `fun1()` that conditionally calls `fun2()`; integration is to create a path where `fun2` can become unused and collectable. Study note: `#ifndef LTO` deliberately changes IR vs replacement-object behavior.
