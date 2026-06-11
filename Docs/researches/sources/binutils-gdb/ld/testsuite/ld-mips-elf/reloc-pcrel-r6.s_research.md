# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/reloc-pcrel-r6.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/reloc-pcrel-r6.s`
MIPSr6 PC-relative test using `auipc` + `%pcrel_lo(x+(2b-1b))` for four globals. Role is verifying label-delta-based low-part relocation resolution. Study matching of each `1:/2:` pair.
