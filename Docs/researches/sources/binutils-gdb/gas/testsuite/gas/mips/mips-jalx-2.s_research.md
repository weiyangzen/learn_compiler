# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips-jalx-2.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-jalx-2.s`
Purpose: tests `jalx` to a local label that is explicitly switched into `mips16` mode and aligned differently. Important configuration is `.set mips16` around label `1:` and `.align 1/2`; risk is incorrect ISA-mode bit handling when the target is local rather than external.
