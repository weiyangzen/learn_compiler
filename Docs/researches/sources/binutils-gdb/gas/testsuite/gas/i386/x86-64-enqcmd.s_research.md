# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-enqcmd.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-enqcmd.s`
Purpose: positive 64-bit `enqcmd/enqcmds` coverage. Important items are 64-bit and 32-bit forms, `%rip/%eip`-relative references, symbol/immediate absolute forms, and Intel `ds:` spellings. Integration role is checking unusual mixed-width/address-size operand rules for ENQCMD; risk/study note: this pairs naturally with the invalid file to understand what the assembler considers legal.
