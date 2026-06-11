# Research: sources/binutils-gdb/gas/testsuite/gas/cris/sep-err-1.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/sep-err-1.s`
Purpose: negative separator test where `nop|moveq 0,r10` should be parsed as an unknown opcode, not two instructions. Integration role: CRIS line-splitting rules. Risk: complements `nosep.s` and `separator.s`.
