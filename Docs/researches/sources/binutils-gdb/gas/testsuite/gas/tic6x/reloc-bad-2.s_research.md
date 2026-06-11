# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/reloc-bad-2.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/reloc-bad-2.s`
Purpose: large negative corpus for applying relocation operators in unsupported places or with unsupported relocation kinds. It spans data directives and many instruction classes with `$DSBT_INDEX`, `$GOT`, `$DPR_*`, and `$PCR_OFFSET`. Integration role is relocation semantic validation; risk is that front-end diagnostics can vary depending on which operand rule trips first.
