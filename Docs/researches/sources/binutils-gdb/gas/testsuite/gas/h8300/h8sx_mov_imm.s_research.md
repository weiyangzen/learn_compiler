# Research: sources/binutils-gdb/gas/testsuite/gas/h8300/h8sx_mov_imm.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/h8300/h8sx_mov_imm.s`
Purpose: exhaustive H8SX immediate-move matrix into registers and many memory/addressing forms, including symbol relocations and boundary immediates. Symbols/config: `.h8300sx`, local `.L1`, global `bar`, implicit `foo`; byte/word/long moves; indirect, pre/post inc/dec, indexed, absolute, and register-indexed destinations. Dependencies/integration: major parser/relocation/encoding stress test for immediate-to-memory handling. Risks/study: symbol/immediate mixing is the critical coverage point, especially absolute `@0xffff8000` vs `@0x18000` and small immediates like `#-1`, `#0x100`.
