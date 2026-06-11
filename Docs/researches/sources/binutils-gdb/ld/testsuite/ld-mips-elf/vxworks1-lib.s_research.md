# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/vxworks1-lib.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/vxworks1-lib.s`
VxWorks PIC-like library function `foo` using `__GOTT_BASE__/__GOTT_INDEX__`, modifying common `x`, calling local/global/external functions, and defining local/global data with function/data pointers. Role is comprehensive VxWorks GOT/PLT/textrel source. Risk: mixed code/data relocations.
