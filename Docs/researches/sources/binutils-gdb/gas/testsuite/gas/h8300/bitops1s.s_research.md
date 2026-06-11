# Research: sources/binutils-gdb/gas/testsuite/gas/h8300/bitops1s.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/h8300/bitops1s.s`
Purpose: H8/300S bit-op coverage with wider absolute address forms. Symbols/config: `.h8300s`; adds `@128:16` and `@65536:32`. Dependencies/integration: validates absolute address-size selection in addition to opcode parsing. Risks/study: the progression `:8/:16/:32` is the key boundary coverage.
