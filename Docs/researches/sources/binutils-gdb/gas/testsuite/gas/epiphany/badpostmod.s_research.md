# Research: sources/binutils-gdb/gas/testsuite/gas/epiphany/badpostmod.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/epiphany/badpostmod.s`
Purpose: negative Epiphany postmodify test focused on illegal destination/base/writeback combinations. Symbols/config: single entry `postmod`; comments mark expected `ERROR` vs `ok` cases for `ldr`, `ldrd`, `ldrb`, `strb`, `strd`. Dependencies/integration: validates backend operand aliasing rules, especially cases where the base register is also an implicit destination. Risks/study: semantics depend on diagnostics, not output bytes.
