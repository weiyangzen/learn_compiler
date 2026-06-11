# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips-macro-ill-nofp.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-macro-ill-nofp.s`
Purpose: negative test for FP-related macros when floating point is disabled, covering `ldc1/lwc1`, `l.d/l.s`, `li.d/li.s`, `sdc1/s.d`, and `trunc.w.*`. Important symbol is data label `d`; risk is accidental acceptance of FP pseudos when no FP unit/support is configured.
