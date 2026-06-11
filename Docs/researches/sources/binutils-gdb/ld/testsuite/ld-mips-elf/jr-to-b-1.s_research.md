# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/jr-to-b-1.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/jr-to-b-1.s`
Purpose: Tests whether a resolved `jr`/`jalr` call pattern to non-MIPS16 target can simplify to direct branch/call. Important symbols/config: function `s`, caller `t`, `%got(s)`, `R_MIPS_JALR` reloc on `jr $25`. Integration/risk/study: linker examines the explicit relocation to decide whether control transfer can be shortened.
