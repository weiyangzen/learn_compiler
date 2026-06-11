# Research: sources/binutils-gdb/gas/testsuite/gas/h8300/multiples.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/h8300/multiples.s`
Purpose: H8/300S multiple-register transfer coverage. Symbols/config: `.h8300s`; `ldm.l @sp+,er*-er*` and `stm.l er*-er*,@-sp` with several range lengths/positions. Dependencies/integration: tests register-range grammar and stack-oriented multiple transfer encodings. Risks/study: range endpoints are the interesting boundary values.
