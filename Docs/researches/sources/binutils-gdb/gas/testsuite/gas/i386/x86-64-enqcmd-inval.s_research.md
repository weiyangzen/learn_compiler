# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-enqcmd-inval.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-enqcmd-inval.s`
Purpose: negative test for invalid 64-bit `enqcmd/enqcmds` operand-size/addressing combinations. Important items are deliberate misuse of `%esi/%eip` memory bases with 64-bit destinations and 64-bit bases with 32-bit destinations, mirrored in Intel syntax. Integration role is ensuring GAS rejects illegal mode/operand combinations for these instructions; risk/study note: intent is diagnostic coverage, not encoding.
