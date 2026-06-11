# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-pic-4c.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-pic-4c.s`
Purpose: Defines explicit call stubs for `f2` and `f3` and calls them from MIPS16 `_start`. Important symbols/config: `.mips16.call.f2`, `.mips16.call.fp.f3`, MIPS16 `jal f2/f3`. Integration/risk/study: tests linker interpretation of preexisting call-stub sections.
