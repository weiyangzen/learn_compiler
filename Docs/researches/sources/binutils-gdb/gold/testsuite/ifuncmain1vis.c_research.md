# Research: sources/binutils-gdb/gold/testsuite/ifuncmain1vis.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/ifuncmain1vis.c`
Purpose: override-visibility variant where the main executable defines `foo`, `foo_hidden`, and `foo_protected` itself. Integration is to test how executable definitions interact with IFUNC-provided pointers and symbol resolution precedence; protected is expected not to compare equal in one case. Risk/study: `noinline` is important so addresses/functions remain materialized for linker/runtime checks.
