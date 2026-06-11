# Research: sources/binutils-gdb/gas/testsuite/gas/h8300/symaddgen.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/h8300/symaddgen.s`
Purpose: small H8/HN function likely targeting symbol/address generation behavior in ordinary code. Symbols/config: `.h8300hn`; label `foo`, stack save/restore of `er6`, stores to `@-4064:16` and to common symbol `_var2`, plus `.comm _var2,2,2`. Dependencies/integration: exercises immediate loads, large negative displacement, symbol-based absolute store, and common symbol relocation. Risks/study: unlike most files, this resembles compiler output.
