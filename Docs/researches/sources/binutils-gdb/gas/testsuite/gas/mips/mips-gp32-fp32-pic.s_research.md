# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips-gp32-fp32-pic.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-gp32-fp32-pic.s`
Purpose: explicit `gp32/fp32` PIC variant of the ABI32 PIC macro test. Key behavior should match `mips-abi32-pic.s`; risk is only that explicit mode flags alter `li.d` or load/store macro selection differently from the generic ABI32 case.
