# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/xcoff-stsym.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/xcoff-stsym.s`
Purpose: XCOFF stab symbol emission around csect-scoped data. Symbols/config: `.bs/.es`, `.stabx`, csect `_main.rw_[RW]`, local data symbols `x.2/y.1`. Integration role: validates debug symbol range markers and symbol naming within csects. Risks/study: useful only if studying old stabs-on-XCOFF support.
