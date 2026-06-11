# Research: sources/binutils-gdb/sim/testsuite/sh/movli.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/movli.s`
Purpose: checks linked/conditional memory operations `movli.l` and `movco.l`. Important symbols are source/target pointers `xptr`, `yptr`, `zptr`, with the second `movco.l` intentionally unlinked and expected to leave `z` unchanged. Integration role is simulator atomic/linked-state coverage.
