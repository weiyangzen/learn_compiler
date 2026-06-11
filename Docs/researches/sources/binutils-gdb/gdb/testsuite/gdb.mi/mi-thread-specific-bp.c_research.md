# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-thread-specific-bp.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-thread-specific-bp.c`
Inline/noinline breakpoint-placement test over `foo()` and `bar()` using global `global_var`. It is small but intentionally mixes always-inlined and noinline code so thread-specific breakpoint logic can be tested against inlined locations.
