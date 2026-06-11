# Research: sources/binutils-gdb/gas/testsuite/gas/mips/ldstla-32.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/ldstla-32.s`
Purpose: default-ISA counterpart of `ldstla-32-mips3.s`, checking the same boundary constants without forcing `mips3`. Integration role is comparison coverage for assembler behavior that may differ when 64-bit-capable instructions are accepted only as macros; risk is inconsistent pseudo expansion or diagnostics versus the explicit-ISA variant.
