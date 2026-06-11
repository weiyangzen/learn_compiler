# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/shlib-unload.h

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/shlib-unload.h`
Purpose: shared header for unload tests. It defines always-inlined `inline_func()` returning `0` and declares exported `foo`/`bar`, so both executable and DSO share one inline definition. Study note: this arrangement helps test breakpoint/symbol behavior around inline code when the DSO vanishes.
