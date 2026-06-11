# Research: sources/binutils-gdb/ld/testsuite/ld-m68hc11/relax-group.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-m68hc11/relax-group.s`
Purpose: Main HC11 `.relax` group semantics test. Important symbols/config: many `ldx/ldy` + `bset/bclr/brset/brclr` groups, wrong-use examples `w1..w5`, page0 symbol `table`. Integration/risk/study: linker must both optimize valid groups and reject/ignore malformed ones while fixing branch offsets around them.
