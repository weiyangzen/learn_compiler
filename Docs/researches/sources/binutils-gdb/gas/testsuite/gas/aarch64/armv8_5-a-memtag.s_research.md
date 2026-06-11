# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/armv8_5-a-memtag.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/armv8_5-a-memtag.s`
Large positive coverage for MTE instructions: tag generation/check (`irg`, `gmi`, `addg`, `subg`, `subp`, `cmpp`) and tagged memory ops (`stg*`, `stgp`, `ldg`, `ldgm`, `stgm`, `stzgm`). Important symbols are expansion macros for register and address-form cross-products; integration role is broad parser/encoder coverage for MTE addressing/writeback/immediate constraints, and the risk is manual completeness because many address bounds are encoded by example rather than by declarative comments.
