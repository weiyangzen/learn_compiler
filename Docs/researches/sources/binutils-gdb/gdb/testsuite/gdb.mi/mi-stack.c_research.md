# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-stack.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-stack.c`
Baseline MI stack inspection source with the same call ladder as `basics.c`, but `callee4` additionally has locals `A`, `B`, `C`, and array `D[3]`, plus a `printf` in `main`. It supports frame/local inspection and stack-listing tests with a slightly richer innermost frame.
