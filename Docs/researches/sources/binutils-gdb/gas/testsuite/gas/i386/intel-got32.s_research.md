# Research: sources/binutils-gdb/gas/testsuite/gas/i386/intel-got32.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/intel-got32.s`
Purpose: Intel-syntax GOT expression test in 32-bit mode. Important symbols/config: `_start`, memory operand `[x1@GOTOFF + x2]`, `.equ x2, 4`; integration role: validates relocation-suffixed symbol arithmetic inside Intel memory syntax; risks/study notes: small file, but it isolates expression parsing around `@GOTOFF`.
