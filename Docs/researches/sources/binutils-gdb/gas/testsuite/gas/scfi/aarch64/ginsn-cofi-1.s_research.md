# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/ginsn-cofi-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/ginsn-cofi-1.s`
Purpose: AArch64 SCFI/ginsn change-of-flow coverage, especially graceful handling of indirect control flow. Symbols/config: `foo`; `bl`, direct `b`, indirect `br`, `blr`, `ret`. Dependencies/integration: CFG builder and ginsn creator should not crash on unsupported indirect branches. Risks/study: indirect edges are intentionally problematic for full SCFI.
