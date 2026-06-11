# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/shreloc1.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/shreloc1.c`
Purpose: first exporting DSO object for relocation tests. It conditionally uses `__dllexport__`, defines static sink `static_var_1`, exported `fn_1(int)` that stores into it, and exported data `extern_var_1`. Study note: pairing with `shreloc.c` checks function and data relocations.
