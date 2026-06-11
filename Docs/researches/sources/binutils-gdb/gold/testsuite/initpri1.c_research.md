# Research: sources/binutils-gdb/gold/testsuite/initpri1.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/initpri1.c`
Purpose: constructor/destructor priority test copied from GCC. Important configuration is GCC version gating plus prioritized `constructor`/`destructor` attributes on `c1/c2/c3`, `d1/d2/d3`, and dual-role `cd4/cd5`; integration is runtime validation that linker preserves init/fini ordering. Risk/study: only works on compilers supporting priority attributes.
