# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/emit-relocs-1a.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/emit-relocs-1a.s`
Purpose: Tests `--emit-relocs` behavior with mergeable sections and self/data references. Important symbols/config: merge sections `.merge1`/`.merge2`/`.merge3`, labels `A`..`E`, data array of symbol pointers/addends. Integration/risk/study: linker must preserve meaningful relocations even when mergeable contents fold.
