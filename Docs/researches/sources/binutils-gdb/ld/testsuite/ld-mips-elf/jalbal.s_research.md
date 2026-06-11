# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/jalbal.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/jalbal.s`
Purpose: RM9000 optimization test where in-range `jal` may convert to `bal`. Important symbols/config: `s1`, `s2`, `s3`, large `.space 0x1fff8`. Integration/risk/study: both forward and backward call distances are engineered around the conversion boundary.
