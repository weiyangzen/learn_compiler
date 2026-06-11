# Research: sources/binutils-gdb/gdb/testsuite/gdb.guile/scm-block.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.guile/scm-block.c`
Nested-block scope fixture with repeated names `i` and `f` across integer, double, and string scopes, plus a “Block break here” return site. It tests Guile-side block/symbol lookup and shadowing; the main risk is accidental optimization if built too aggressively, since locals must remain inspectable.
