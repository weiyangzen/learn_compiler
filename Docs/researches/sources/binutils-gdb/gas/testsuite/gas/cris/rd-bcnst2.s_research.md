# Research: sources/binutils-gdb/gas/testsuite/gas/cris/rd-bcnst2.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-bcnst2.s`
Purpose: parser/disassembly corner case with `bmi x0x42`, where the operand looks partly numeric but is a symbol token. `nop` keeps layout simple for dump comparison. Study note: this isolates tokenization behavior.
