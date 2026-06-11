# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/shreloc.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/shreloc.c`
Purpose: relocation/import test across shared-library boundaries. It uses `ATTRIBUTES` to mark imports on Windows/Cygwin, references external functions `fn_1`, `fn_2` and variables `extern_var_1`, `extern_var_2`, and calls/functions them from `main`. Study note: this is mainly about relocation and imported-symbol handling, not logic.
