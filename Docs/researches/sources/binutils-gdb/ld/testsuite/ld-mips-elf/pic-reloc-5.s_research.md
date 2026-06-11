# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-reloc-5.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-reloc-5.s`
PIC/TLS relocation sample using `%hi/%lo` on local label and `bar`, plus `%tprel_hi/%tprel_lo` for `local_tls` and `global_tls` in `.tbss`. Role is checking PIC-compatible relocation emission. Risk: local vs global TLS local-exec encoding.
