# Research: sources/binutils-gdb/gas/testsuite/gas/mips/elf-consthilo.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-consthilo.s`
Constant `%hi/%lo` relocation pairing test under strict settings (`.set nomacro`, `.set noat`). It uses `.equ addr, 0xdeadbeef` and a manual `lui`/`lb` pair to ensure constant hi/lo fixups are emitted correctly.
