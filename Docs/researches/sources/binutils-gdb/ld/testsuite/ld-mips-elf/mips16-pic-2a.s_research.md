# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-pic-2a.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/mips16-pic-2a.s`
Purpose: Tests which MIPS16 PIC stubs must remain when referenced by absolute relocations or PIC calls. Important symbols/config: multiple `lstub/hstub/gstub` declarations, MIPS16 `foo`, data `.word` references. Integration/risk/study: mixes code and data references because stub GC rules differ.
