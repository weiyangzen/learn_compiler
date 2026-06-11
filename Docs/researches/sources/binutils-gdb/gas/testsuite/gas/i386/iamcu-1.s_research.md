# Research: sources/binutils-gdb/gas/testsuite/gas/i386/iamcu-1.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/iamcu-1.s`
Purpose: positive IAMCU-focused subset covering `movsx`/`movzx` aliases in both syntaxes. Important symbols/config: no labels, just width/sign-extension matrices and `.intel_syntax noprefix`; integration role: likely shared include target for IAMCU mode tests to confirm accepted baseline instructions; risks/study notes: useful as the “allowed” comparison against the invalid IAMCU files.
