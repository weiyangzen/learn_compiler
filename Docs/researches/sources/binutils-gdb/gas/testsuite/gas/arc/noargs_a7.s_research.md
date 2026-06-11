# Research: sources/binutils-gdb/gas/testsuite/gas/arc/noargs_a7.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/noargs_a7.s`
Purpose: no-operand mnemonic recognition for ARC700. Important symbols/config: `.cpu ARC700`, instructions like `rtie`, `sleep`, `nop_s`, `trap0`, `rtsc`. Dependencies: opcode table keyed by architecture. Integration role: quick sweep ensuring mnemonic availability on ARC700. Risks/study: absence of operands makes this mostly name/arch gating coverage.
