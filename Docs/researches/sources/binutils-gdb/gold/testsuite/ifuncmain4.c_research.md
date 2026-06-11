# Research: sources/binutils-gdb/gold/testsuite/ifuncmain4.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/ifuncmain4.c`
Purpose: single-translation-unit IFUNC test by textual inclusion of `ifuncmod1.c` and `ifuncmain1.c`. Integration role is to check STT_GNU_IFUNC works even when provider and consumer are compiled together. Risk/study: inclusion-based composition can change static symbol scope and is deliberate.
