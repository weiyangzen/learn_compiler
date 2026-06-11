# Research: sources/binutils-gdb/ld/testsuite/ld-m68hc11/adj-brset.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-m68hc11/adj-brset.s`
Purpose: Regression test for branch-offset adjustment after HC11 linker relaxation of nearby instructions. Important symbols/config: many `brclr/brset` forms across `x`, `y`, and direct/page0 modes, plus relaxed `addd _toto`. Integration/risk/study: comments are the spec; linker must retarget branch displacements as earlier instructions shrink.
