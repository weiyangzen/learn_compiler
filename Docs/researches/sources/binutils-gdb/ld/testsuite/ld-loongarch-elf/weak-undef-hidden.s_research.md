# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/weak-undef-hidden.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/weak-undef-hidden.s`
Purpose: PC-relative relocation test against weak hidden undefined symbol with large addends. Important symbols/config: `la.pcrel`, `pcaddi`, `.weak/.hidden undef`, large positive and negative addends. Integration/risk/study: stresses linker treatment of hidden-weak undefineds under different PC-relative encodings.
