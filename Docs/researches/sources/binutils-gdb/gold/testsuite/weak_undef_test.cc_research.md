# Research: sources/binutils-gdb/gold/testsuite/weak_undef_test.cc

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/weak_undef_test.cc`
- Purpose: main weak-undefined-symbol regression test for executables and DSOs.
- Symbols/config: weak externs `no_such_symbol_`, `link_time_only`, pointers `p1/p2`, strong `v2 = 42`, calls `t1/t2/t3`, checks addresses/pointers for nullness. Integration: detects both improper runtime resolution of unresolved weak refs and proper resolution of weak refs from DSO back to main. Risk/study: one check is disabled for PIC/aarch64 because GOT usage changes address semantics.
