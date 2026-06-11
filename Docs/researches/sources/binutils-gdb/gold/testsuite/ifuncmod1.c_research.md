# Research: sources/binutils-gdb/gold/testsuite/ifuncmod1.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/ifuncmod1.c`
Purpose: main provider module for IFUNC tests. It defines hidden `global = -1`, three IFUNC exports `foo`, `foo_hidden`, `foo_protected`, applies `.hidden`/`.protected` directives, and exposes getter functions that both call and return the IFUNCs while filling `ret_foo*`; integration is central to many `ifuncmain*` programs. Risk/study: mixes source-level and asm-level visibility control, which is easy to misread.
