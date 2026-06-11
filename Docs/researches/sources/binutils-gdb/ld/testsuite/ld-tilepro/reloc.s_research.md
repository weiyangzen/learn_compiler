# Research: sources/binutils-gdb/ld/testsuite/ld-tilepro/reloc.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tilepro/reloc.s`
TilePro relocation corpus analogous to the Tile-Gx file. It covers branches to external functions, many immediate forms (`movei`, `moveli`, `addli`, `auli`, `swadd`, `mm`, `shli`), PC-relative expressions to `external1` and `external_data1`, and corresponding data relocations. Integration is broad relocation validation for TilePro-specific encodings such as `lo16/hi16/ha16`. Risk/study: compare with Tile-Gx to see how the same concepts map to a different immediate-splitting scheme.
