# Research: sources/binutils-gdb/gas/testsuite/gas/frv/fr450-spr.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/frv/fr450-spr.s`
Purpose: special-register namespace coverage for FR450 `movgs`. Symbols/config: long list of SPR names (`psr`, `pcsr`, `hsr0`, `epcr0`, `ear15`, `timerd`, `dbmr11`, etc.) with comments showing numeric encodings. Dependencies/integration: validates symbolic SPR lookup and encoding mapping. Risks/study: this is effectively a golden name table; mismatches usually mean register database regressions.
