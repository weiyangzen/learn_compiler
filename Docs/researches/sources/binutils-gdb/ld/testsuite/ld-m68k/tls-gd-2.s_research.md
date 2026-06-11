# Research: sources/binutils-gdb/ld/testsuite/ld-m68k/tls-gd-2.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-m68k/tls-gd-2.s`
Purpose: Full TLS GD usage sequence with GOT setup and `__tls_get_addr`. Important symbols/config: `_GLOBAL_OFFSET_TABLE_@GOTPC`, `pea x@TLSGD(%a5)`, second raw `x@TLSGD` addend use. Integration/risk/study: covers both descriptor address formation and resolver call path.
