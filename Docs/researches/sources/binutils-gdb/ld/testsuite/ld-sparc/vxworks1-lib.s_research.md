# Research: sources/binutils-gdb/ld/testsuite/ld-sparc/vxworks1-lib.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sparc/vxworks1-lib.s`
SPARC VxWorks-style library test. Function `foo` loads `__GOTT_BASE__` and `__GOTT_INDEX__`, accesses GOT entry for `x`, increments `*x`, then calls `slocal` and `sexternal`; `sglobal`, a data pointer to `slocal`, and common `x` are also defined. Integration checks VxWorks GOT conventions, local/global/external call handling, and likely text relocations. Risk/study: direct `call sexternal` appears twice, likely probing stub sharing or relocation repetition.
