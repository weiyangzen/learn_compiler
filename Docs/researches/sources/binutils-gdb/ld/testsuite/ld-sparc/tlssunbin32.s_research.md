# Research: sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunbin32.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunbin32.s`
32-bit SPARC “Sun” style TLS executable/shared test focusing on IE->LE and direct `%g7` access. It defines many `.tbss` globals/locals, computes hidden `_GLOBAL_OFFSET_TABLE_`, then tests `%tie_*` IE sequences for external/shared/executable/local/hidden symbols plus `%tle_*` LE sequences and direct loads/stores via `%g7`. Integration role is validating Solaris-style TLS relocation lowering in a final binary. Risk/study: comments separate ordinary IE, IE->LE, and direct-`%g7` forms cleanly.
