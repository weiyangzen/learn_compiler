# Research: sources/binutils-gdb/ld/testsuite/ld-sparc/vxworks1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sparc/vxworks1.s`
SPARC executable-side VxWorks driver. `_start` calls `foo`, `sexternal`, and `sglobal`, then returns; `sexternal` is defined locally. Integration is end-to-end linkage with the VxWorks-style library. Risk/study: this tests resolution and call plumbing, not computation.
