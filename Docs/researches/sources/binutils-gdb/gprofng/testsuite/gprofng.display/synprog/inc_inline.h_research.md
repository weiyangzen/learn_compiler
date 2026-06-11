# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/inc_inline.h

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/inc_inline.h`
Defines `ext_inline_code(int)` and optionally annotates it with `always_inline` unless `NO_INLINE` is set, so `endcases.c` can compare local inline bodies with header-provided inline bodies. Despite the naming, it is not `static inline`; that matters because cross-TU inclusion would violate normal one-definition expectations.
