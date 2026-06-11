# Research: sources/binutils-gdb/ld/testsuite/ld-visium/reloc2.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-visium/reloc2.s`
Support file for `reloc1.s`. It defines absolute `abs1 = 0x1000`, data symbol `data1`, text symbol `text1`, and an absolute-ish `text2 = . + 65536`. Purpose is to force interesting relocation values and section-relative expressions. Study note: `text2` is not a real label at current location; it is a computed symbol.
