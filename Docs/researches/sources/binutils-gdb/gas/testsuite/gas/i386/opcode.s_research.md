# Research: sources/binutils-gdb/gas/testsuite/gas/i386/opcode.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/opcode.s`
Purpose: very large AT&T-syntax baseline corpus enumerating classic i386 opcode forms and aliases, parallel in spirit to `intel.s`. Important symbols/config: label `foo`, many instruction families, suffix forms, string ops, MMX, control transfer, system instructions, `.insn` probes near end; integration role: canonical opcode/encoder regression source for AT&T syntax; risks/study notes: because it is exhaustive, use it as a reference map rather than reading linearly.
