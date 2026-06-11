# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-pic-4a.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-pic-4a.s`
Purpose: Tests odd case where a MIPS16 function stub is defined in a different file than the real function. Important symbols/config: `.mips16.fn.f1` stub with `R_MIPS_NONE` to `f1`, dummy exported `f2` and `f3`. Integration/risk/study: linker should still connect stub and implementation meaningfully.
