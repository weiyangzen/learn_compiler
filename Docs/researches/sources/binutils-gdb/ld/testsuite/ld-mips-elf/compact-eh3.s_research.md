# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/compact-eh3.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/compact-eh3.s`
Purpose: Compact EH producer that calls `compact3a` but omits callee-side FDE data. Important symbols/config: `main`, `jal compact3a`, `.cfi_fde_data 0x3,0x42`. Integration/risk/study: contrasts with `compact-eh1*` to test fallback/validation behavior.
