# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/start.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/start.s`
Declares many canonical entry aliases (`start`, `_start`, `__start`, `main`, `_main`) at one location, ending with `.dc.a 0`. Role is generic entry-symbol provider. Study how linkers choose defaults among common names.
