# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/provide_sym.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/provide_sym.s`
Purpose: Branch-relocation test against undefined `fun1`. Important symbols/config: `main`, `%b16`, `%b21`, `%b26` branch encodings. Integration/risk/study: likely paired with linker-script `PROVIDE` logic elsewhere; here the important coverage is that all branch relocation sizes target the same symbol.
