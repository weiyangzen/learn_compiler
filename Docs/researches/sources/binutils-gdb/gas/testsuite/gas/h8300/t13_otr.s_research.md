# Research: sources/binutils-gdb/gas/testsuite/gas/h8300/t13_otr.s

Source group: `group-000226-d699c761813e`
Grouped report: `Docs/researches/groups/group-000226-d699c761813e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/h8300/t13_otr.s`
“Others” bucket for H8/300SX control-flow and system instructions: short/long branches, bit-conditional branch forms, `jmp/jsr`, `rts/rte` variants, traps, `ldc/stc`, CCR/EXR logical ops, `sleep`, and `nop`, with layout influenced by `.org`, `lab_12`, and global `_start`. It integrates as non-ALU assembler coverage for displacement calculation and privileged/control register syntax; study notes are the visible branch offset formulas (`.+2`, `.+4`) and the risks of silent offset/comment mismatches.
