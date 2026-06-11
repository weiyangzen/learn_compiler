# Research: sources/binutils-gdb/sim/testsuite/d10v/t-dbt.s

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/d10v/t-dbt.s`
Tests D10V debug-trap handling: rewrites the DBT vector in mapped instruction memory to jump to `success`, executes `dbt`, then checks `PSW` bits. Important integration piece is self-patching the vector table through DMAP/IMAP.
