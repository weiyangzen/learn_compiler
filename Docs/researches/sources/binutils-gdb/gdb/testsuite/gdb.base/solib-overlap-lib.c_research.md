# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/solib-overlap-lib.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-overlap-lib.c`
Purpose: DSO for overlapping-symbol tests. It exports `libsym()` and optionally `libsymb()` under `SYMB`, letting the harness build slightly different symbol sets. Study note: intended for address/symbol overlap scenarios, not program behavior.
