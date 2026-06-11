# Research: sources/binutils-gdb/gas/testsuite/gas/mips/fpr-asm-names.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/fpr-asm-names.s`
Assembler-side named-FPR coverage across several ABI models (`ABI_32`, `ABI_O64`, `ABI_N32`, `ABI_64`, `EABI32`, `EABI64`). Important configuration is the `MIPS_SIM` conditional assembly; this file validates that ABI-specific alias names map to the right physical FPRs.
