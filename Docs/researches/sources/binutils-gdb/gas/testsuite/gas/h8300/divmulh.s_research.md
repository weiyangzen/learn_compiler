# Research: sources/binutils-gdb/gas/testsuite/gas/h8300/divmulh.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/h8300/divmulh.s`
Purpose: H8/300H multiply/divide coverage with signed/unsigned and byte/word forms. Symbols/config: `.h8300h`; `divxu.b/.w`, `divxs.b/.w`, `mulxu.b/.w`, `mulxs.b/.w`. Dependencies/integration: validates suffix parsing and extended destination register classes (`er1`). Risks/study: width suffix is the main feature under test.
