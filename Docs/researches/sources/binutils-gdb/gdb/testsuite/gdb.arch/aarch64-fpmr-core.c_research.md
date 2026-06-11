# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-fpmr-core.c

Source group: `group-000367-ff05732dcf14`
Grouped report: `Docs/researches/groups/group-000367-ff05732dcf14_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-fpmr-core.c`
Purpose: seeds the AArch64 FPMR system register, then crashes to create inspectable state in a core file. Important symbols: `crash_address = 0`, `set_fpmr(uint64_t)`, and deliberate null write; dependency is an assembler/runtime that accepts raw `.inst 0xd51b4440` as `msr fpmr, x0`. Integration/risk/study: role is corefile register preservation for a new architectural register; risk is hardware/toolchain support lag and intentional crash behavior.
