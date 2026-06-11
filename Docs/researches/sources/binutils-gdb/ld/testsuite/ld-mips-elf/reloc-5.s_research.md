# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/reloc-5.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/reloc-5.s`
Loads `%gp_rel(i)` from `.sbss` after forcing `.sdata` to 64K. Purpose is GP-relative range/overflow testing. Risk/study: SDA window limits and sbss placement.
