# Research: sources/binutils-gdb/gas/testsuite/gas/i386/intel-got64.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/intel-got64.s`
Purpose: Intel-syntax GOT/PCREL expression coverage in 64-bit mode. Important symbols/config: `movabs eax, [x1@GOTOFF + x2]`, `push [rip + x1@GOTPCREL + x2]`, `.equ x2, 8`; integration role: tests relocation parsing in Intel syntax with 64-bit-only addressing features; risks/study notes: note the odd `movabs eax` form, which is parser-focused rather than “normal” handwritten assembly style.
