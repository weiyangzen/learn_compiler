# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/reloc-1a.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/reloc-1a.s`
Dense relocation matrix around `_start/tstarta/t32a`, `%hi/%lo`, `%got`, `%gp_rel`, and `jal` with boundary addends; `.org 0xfff0` forces address-sensitive edges. Role is gold-standard source for expected relocation values. Study 0x7ff0/0x8010 carry boundaries carefully.
