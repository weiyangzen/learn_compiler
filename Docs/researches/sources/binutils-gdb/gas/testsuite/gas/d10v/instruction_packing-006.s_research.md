# Research: sources/binutils-gdb/gas/testsuite/gas/d10v/instruction_packing-006.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/d10v/instruction_packing-006.s`
Purpose: explicit test that sequence-control operands (`bl`, `jl`, `trap`, `sleep`, `wait`, `stop`, `dbt`, `bra`, `jmp`, `rte`, `rtd`) require packing with inserted `nop`s. Each test pairs a control op with `ldi r0,#1`. Integration role: hazard resolution by the assembler.
