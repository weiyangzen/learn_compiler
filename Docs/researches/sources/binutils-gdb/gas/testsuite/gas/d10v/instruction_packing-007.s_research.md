# Research: sources/binutils-gdb/gas/testsuite/gas/d10v/instruction_packing-007.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/d10v/instruction_packing-007.s`
Purpose: debug-info-related packing behavior test, as comments explain `-gstabs --no-gstabs-packing` inserts nops while other modes do not. Visible source is a sequence of `ldi.{l,s}` and `jmp`. Study note: harness options, not source shape, determine expected packed output.
