# Research: sources/binutils-gdb/gas/testsuite/gas/d10v/label-001.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/d10v/label-001.s`
Purpose: large D10V label/alignment stress test with dozens of aligned labels and a very long NOP region before `.L_error` references. It likely exercises long label references and alignment/packing around `ldi r0,#.L_error` and `brf0t .L_error`. Risk/study: layout scale is the test, not opcode diversity.
