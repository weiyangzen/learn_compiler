# Research: sources/binutils-gdb/ld/testsuite/ld-arm/pcrel-shared.s

Source group: `group-000499-222dd1198ac6`
Grouped report: `Docs/researches/groups/group-000499-222dd1198ac6_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arm/pcrel-shared.s`
Purpose: shared-link regression for cross-section PC-relative `movw/movt + add pc` relocations. Key symbol: hidden `symbol` in `.data`; role is to ensure `ld -shared` does not emit bogus dynamic relocs/TEXTRELs for such cases.
