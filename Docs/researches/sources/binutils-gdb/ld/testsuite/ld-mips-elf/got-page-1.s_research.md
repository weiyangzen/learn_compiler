# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-1.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/got-page-1.s`
Purpose: 32-bit `%got/%lo` page-sharing stress test across many addends and huge BSS objects. Important symbols/config: repeated accesses to `foo`/`bar` with varied offsets, giant `.bss.foo` and `.bss.bar`. Integration/risk/study: comments note expected page counts; linker GOT-page coalescing is the target.
