# Research: sources/binutils-gdb/gas/testsuite/gas/h8300/t01_mov.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/h8300/t01_mov.s`
Purpose: massive H8SX golden-encoding regression for `mov*`, `ldm/stm`, `eepmov`, `movmd`, and related transfer instructions. Symbols/config: `.h8300sx`; every instruction line carries expected opcode bytes in comments, and covers immediate, register, indirect, indexed, absolute, pre/post inc/dec, and memory-to-memory forms. Dependencies/integration: critical binary-tooling file for exact encoding selection, not just syntax acceptance. Risks/study: the hex comments are the oracle; any assembler change here is likely an encoding regression.
