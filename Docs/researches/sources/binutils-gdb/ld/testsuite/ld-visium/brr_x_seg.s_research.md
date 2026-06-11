# Research: sources/binutils-gdb/ld/testsuite/ld-visium/brr_x_seg.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-visium/brr_x_seg.s`
Visium invalid/edge branch test crossing sections. It branches from `.text` to `L1` placed in `.data`, alongside data symbol `start`. Integration checks linker diagnostics or handling for `brr` to a non-text target. Risk/study: cross-segment branch semantics are the whole point.
