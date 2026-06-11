# Research: sources/binutils-gdb/ld/testsuite/ld-msp430-elf/main-with-data-bss-unique-sec.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-msp430-elf/main-with-data-bss-unique-sec.s`
Compiler-generated MSP430 program with variables split into unique `.data.glob_var_array` and `.bss.glob_bss_array` sections, and `main` iterating over them. Role is testing unique-section lowering/mapping. Study transformed section names and array accesses.
