# Research: sources/binutils-gdb/gas/testsuite/gas/z80/arith.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/z80/arith.s`
Purpose: broad Z80 arithmetic/logic opcode coverage. Important symbols/configuration: `.org 0`; covers 8-bit ALU ops with registers, `(hl)`, `(ix+d)`, `(iy+d)`, immediates, plus 16-bit `add/adc/sbc/inc/dec` on `hl/ix/iy/sp`. Dependencies/integration: tests core Z80 parser/encoder breadth. Risks/study: foundational reference for arithmetic operand forms.
