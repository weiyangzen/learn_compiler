# Research: sources/binutils-gdb/gas/testsuite/gas/i386/intelok.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/intelok.s`
Purpose: positive counterpart to `intelbad.s`, showing accepted Intel-syntax forms for operand sizes, memory references, expressions, offsets, and control-transfer operands. Important symbols/config: optional `USE_DIRECTIVE`, label `start`, symbolic `x`/`xtrn`; integration role: serves as the valid grammar corpus for Intel syntax; risks/study notes: best read side-by-side with `intelbad.s` to see exactly what the parser accepts.
