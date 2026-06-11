# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-sdrasp.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-sdrasp.s`
Single-instruction test for `sd $31, 0($29)` in MIPS16 mode. It likely targets special stack-pointer/return-address store encoding selection, so regression risk is instruction canonicalization around `$sp`/`$ra`.
