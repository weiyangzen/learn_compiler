# Research: sources/binutils-gdb/gas/testsuite/gas/cris/sep-err-2.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/sep-err-2.s`
Purpose: negative separator test where `|` after a valid instruction body corrupts operands rather than starting a second opcode. The expected diagnostic is operand-related. Study note: exercises a different parse path than `sep-err-1.s`.
