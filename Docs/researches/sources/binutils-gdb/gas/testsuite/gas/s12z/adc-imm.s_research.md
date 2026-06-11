# Research: sources/binutils-gdb/gas/testsuite/gas/s12z/adc-imm.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/s12z/adc-imm.s`
Purpose: positive immediate-form coverage for `adc` across differently sized D registers. Symbols/config: tests 8-, 16-, and larger immediates on `d0..d7`. Dependencies/integration: validates operand-size inference per destination register class. Risks/study: useful for width-selection behavior and sign/zero handling of immediates.
