# Research: sources/binutils-gdb/gas/testsuite/gas/i386/ilp32/movdir.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/ilp32/movdir.s`
Purpose: x32 coverage for `movdiri`/`movdir64b` with 64-bit ISA semantics but ILP32 operand/addressing combinations. Important symbols/config: `_start`, RIP/EIP-relative and absolute DS forms, Intel memory-size qualifiers; integration role: checks assembler operand validation for these newer data-movement instructions in x32 ABI mode; risks/study notes: destination/source operand order differences between syntaxes are the main thing to verify.
