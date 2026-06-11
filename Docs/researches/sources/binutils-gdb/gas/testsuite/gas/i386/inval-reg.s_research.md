# Research: sources/binutils-gdb/gas/testsuite/gas/i386/inval-reg.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/inval-reg.s`
Purpose: negative test for mixed register-size operands in instructions that require matched widths. Important symbols/config: illegal `%bx` with `%ecx` across `xchg`, `imul`, shifts, bit test family, `cmov*`, `popcnt`, `lzcnt`; integration role: semantic checker for register class/width compatibility; risks/study notes: very direct file with little parser complexity.
