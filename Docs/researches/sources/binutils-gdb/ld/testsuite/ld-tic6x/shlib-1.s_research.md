# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/shlib-1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/shlib-1.s`
Primary TIC6X shared-library object. It defines hidden `sub1`, exported `sub0` which sets up stack/DSBT base and calls `sub`, `sub0`, `sub1`, plus near-data object `a` pointing to `sub0`, weak `g1`, object `g2` pointing to `g1`, and hidden common `c`. Integration covers DSBT-based shared calls, self-calls, hidden/local symbols, and data relocations inside a DSO. Risk/study: mixed code/data symbol semantics in one file make it a compact shared-library test surface.
