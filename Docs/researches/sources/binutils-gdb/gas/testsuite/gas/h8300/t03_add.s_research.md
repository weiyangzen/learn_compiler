# Research: sources/binutils-gdb/gas/testsuite/gas/h8300/t03_add.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/h8300/t03_add.s`
Purpose: H8SX golden-encoding regression for `add.b/.w/.l` across immediate, register, memory, indexed, absolute, and memory-to-memory forms. Symbols/config: `.h8300sx`; exhaustive operand matrix with expected opcode bytes in comments, spanning both source and destination addressing modes. Dependencies/integration: very strong exact-encoding coverage for arithmetic plus addressing-mode interaction. Risks/study: like `t01_mov.s`, treat comment bytes as the truth source; the file is too broad to read sequentially without grouping by operand family.
