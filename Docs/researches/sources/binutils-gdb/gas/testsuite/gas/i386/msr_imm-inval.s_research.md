# Research: sources/binutils-gdb/gas/testsuite/gas/i386/msr_imm-inval.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/msr_imm-inval.s`
Purpose: negative test for illegal MSR_IMM instruction forms with explicit immediates. Important symbols/config: `rdmsr $51515151, %eax`, `wrmsrns %eax, $51515151`; integration role: validates operand constraints for newer MSR instructions; risks/study notes: tiny, purely semantic.
