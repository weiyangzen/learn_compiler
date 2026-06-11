# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zabha.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zabha.s`
Purpose: positive sweep for byte/halfword AMO instructions from Zabha, across plain, `.aq`, `.rl`, and `.aqrl` orderings. Important symbols are the full matrix of AMO arithmetic/logical ops plus `amocas.{b,h}`. Integration role is extension opcode availability and acquire/release suffix parsing; risk is suffix handling or width-specific opcode selection.
