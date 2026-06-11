# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/shreloc2.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/shreloc2.c`
Purpose: second exporting DSO object mirroring `shreloc1.c`. It exports `fn_2(int)` and `extern_var_2`, with private `static_var_2` as side-effect storage. Study note: duplicated structure helps isolate per-object relocation resolution.
