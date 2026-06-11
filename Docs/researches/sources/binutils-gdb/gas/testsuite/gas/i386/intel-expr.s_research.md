# Research: sources/binutils-gdb/gas/testsuite/gas/i386/intel-expr.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/intel-expr.s`
Purpose: Intel-syntax expression grammar test for unary/binary operators and reserved size/distance keywords used as values. Important symbols/config: operators `mod/shl/shr/and/xor/or/eq/ne/le/lt/ge/gt`, pseudo-keywords `byte/word/.../zmmword`, `near/far`, mode switches `.code16/.code32/.code64`; integration role: ensures the Intel-expression parser tokenizes keywords correctly by context; risks/study notes: the interesting hazard is ambiguity between size keywords as syntax markers and as literal expression atoms.
