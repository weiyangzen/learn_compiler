# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/common.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/common.s`
C6x common-symbol test file defining small common `x` and common `y`. Purpose is linker allocation/alignment handling for `.scomm` versus `.comm`. Integration is often paired with relocation or symbol-resolution tests. Study note: alignments differ (`4,4` vs `8,4` size/alignment pairings).
