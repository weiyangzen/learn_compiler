# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/shlib-app-1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/shlib-app-1.s`
TIC6X application-side shared-library test. Function `fish` loads DSBT base, uses `callp`/`b` to `sub0` and itself, accesses direct and GOT forms of `a`/`b`, and materializes `$DPR_GOT` addresses; it also defines near-data `b` and weak objects `g1/g2` through `w`. Integration is executable-to-DSO call/data relocation behavior. Risk/study: it deliberately mixes direct near-data and GOT-based access to the same symbols.
