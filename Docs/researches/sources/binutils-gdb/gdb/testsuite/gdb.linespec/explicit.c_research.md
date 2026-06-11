# Research: sources/binutils-gdb/gdb/testsuite/gdb.linespec/explicit.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.linespec/explicit.c`
C analogue of the explicit linespec test: static `myfunction` with labels `top`/`done`, unique helper `my_unique_function_name`, looped calls in `main`, external tail call to `myfunction2`, and custom `_start`. It provides named lines, labels, and a unique function symbol for explicit breakpoint syntax; the custom `_start` makes startup mapping slightly less conventional.
