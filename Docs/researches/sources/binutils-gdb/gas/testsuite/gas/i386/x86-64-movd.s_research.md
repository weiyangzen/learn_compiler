# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-movd.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-movd.s`
Purpose: tests `movd/vmovd` register and memory forms in 64-bit mode, including EVEX spellings. Important items: AT&T allows `%rax` with `movd/vmovd`; Intel block distinguishes dword/qword/register forms and includes some intentionally broad spellings. Integration role: width resolution and syntax normalization for MOVD-family instructions. Risks/study notes: good study file for GAS’s accepted aliases versus architectural naming strictness.
