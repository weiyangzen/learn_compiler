# Research: sources/binutils-gdb/gas/testsuite/gas/msp430/opcode.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/msp430/opcode.s`
Purpose: broad positive MSP430 opcode/operand coverage plus a historical disassembler regression. Important symbols/config: `.arch msp430f123`, `foo`, `main`, `.comm a/b/c/d`, runtime helper calls `#__floatsisf` and `#__stop_progExec__`. Integration role: exercises core ALU, stack, shifts, calls, absolute memory refs, alignment, and a final `add &0x200, &0x172` case called out as a Jan 2 2004 bug trigger. Risks/study: relies on MSP430 calling/register conventions and pseudo-reloc syntax like `llo(240)`.
