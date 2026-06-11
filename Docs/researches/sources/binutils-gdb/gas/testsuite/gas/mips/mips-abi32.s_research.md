# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips-abi32.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-abi32.s`
Purpose: non-PIC ABI32 baseline for the same macro families as `mips-abi32-pic.s`, with comments documenting expected non-GOT expansions. Integration role is comparison against the PIC version; risk is mostly GP-relative small-data handling versus `lui/addiu` absolute sequences.
