# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/shlib-unload-lib.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/shlib-unload-lib.c`
Purpose: shared-library side of unload tests. It includes `shlib-unload.h` and defines `foo`/`bar` that both return `inline_func()`, giving two exported functions whose bodies may inline away interesting code. Study note: the header’s always-inline helper is part of the test because GDB must cope with inlined code across library unload.
