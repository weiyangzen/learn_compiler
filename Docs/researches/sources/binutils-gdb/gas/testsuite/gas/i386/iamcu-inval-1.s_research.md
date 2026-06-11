# Research: sources/binutils-gdb/gas/testsuite/gas/i386/iamcu-inval-1.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/iamcu-inval-1.s`
Purpose: negative IAMCU testcase mixing disallowed FPU/SSE/control directives with valid-looking general instructions. Important symbols/config: `fnstsw`, `fstsw`, `cmove`, `nopw`, `movq`, `movnti`, final `.arch generic32`; integration role: checks both illegal instruction handling and invalid architecture-directive transitions in IAMCU mode; risks/study notes: diagnostics may be instruction-specific, so this file is best read as a bundle of forbidden feature probes.
