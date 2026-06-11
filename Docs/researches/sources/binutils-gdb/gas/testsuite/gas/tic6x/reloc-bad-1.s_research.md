# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/reloc-bad-1.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/reloc-bad-1.s`
Purpose: negative relocation test for an unrepresentable expression `a-b` in `.word` data. It is intentionally minimal so only the relocation-resolution failure is observed. Risk is resolution-time, not parse-time, behavior.
