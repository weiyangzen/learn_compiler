# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-optimout-repeat.c

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-optimout-repeat.c`
Tiny source declaring an anonymous struct with `int i; int xxx[0x100];` initialized as `v = {0}` and returning `v.i`. Purpose is to induce optimizer-driven disappearance of most of `v` while retaining debug metadata. No dependencies beyond standard C. Study note: paired `.S` is the meaningful artifact; source just explains why the debug entry describes a mostly constant, non-materialized object.
