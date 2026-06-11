# Research: sources/binutils-gdb/gas/testsuite/gas/arm/msr-reg.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/msr-reg.s`
Positive syntax-coverage test for ARM `msr` special-register operands under `.syntax unified`; it enumerates APSR/CPSR/SPSR names and every flag-field permutation, including deprecated `msr APSR,r9`. Dependencies are the ARM parser and status-register operand decoder; integration-wise this is a broad accept-list test, and the main risk is regressions in alias normalization or flag-combination parsing.
