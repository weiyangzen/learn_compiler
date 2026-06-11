# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/nopic-global.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/nopic-global.s`
Purpose: GCC-emitted LoongArch test for accessing external `g_nopic` without local definition. Important symbols/config: `main`, `%got_pc_hi20/%got_pc_lo12`, PLT calls to `printf`/`abort`, and full DWARF/CFI payload from `-g -O0`. Integration/risk/study: validates GOT-based nonlocal data access and debug-section preservation; the key path is compare against `0x12345678`, not the bulky DWARF tables.
