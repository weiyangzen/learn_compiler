# Research: sources/binutils-gdb/gdb/testsuite/gdb.guile/scm-frame.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.guile/scm-frame.c`
General frame/block fixture: `f1` calls `f2`, and `block()` recreates nested shadowed locals with a block breakpoint. It supports Guile APIs for frame walking, argument inspection, and lexical blocks; the code is intentionally compact but covers both call chains and nested scopes.
