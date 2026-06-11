# Research: sources/binutils-gdb/ld/testsuite/ld-tilegx/external.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tilegx/external.s`
Tile-Gx support object defining callable symbols `external1/2`, many absolute-value globals (`external_5a`, `external_64b`, etc.), and aligned data symbol `external_data1`. Purpose is to provide relocation targets across multiple width/encoding classes. Integration is purely as a provider for `reloc.s`. Study note: the absolute constants are chosen to hit signed/unsigned boundary cases.
