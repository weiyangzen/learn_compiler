# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/dsbt-index.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/dsbt-index.s`
Minimal C6x DSBT relocation test. The single instruction loads through `$DSBT_index(__c6xabi_DSBT_BASE)` using register `B14`, directly targeting the DSBT index relocation form. Integration is linker support for DSBT-based shared-library addressing. Study note: `.nocmp` avoids assembler instruction packing noise.
