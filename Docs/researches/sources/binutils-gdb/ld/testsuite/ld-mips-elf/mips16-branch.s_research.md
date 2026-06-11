# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-branch.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-branch.s`
Purpose: Branch-to-MIPS16 target distance test. Important symbols/config: global `bar` defined after `.space 0x1000`, `bar` marked `.set mips16`. Integration/risk/study: linkers must preserve ISA-bit semantics in branch relocations.
