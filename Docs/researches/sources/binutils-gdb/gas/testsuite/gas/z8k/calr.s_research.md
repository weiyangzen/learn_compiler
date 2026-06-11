# Research: sources/binutils-gdb/gas/testsuite/gas/z8k/calr.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/z8k/calr.s`
Purpose: mixed `calr` range/label interaction test. Important symbols: `label1/label2/label3`, `.space 4088`. Dependencies/integration: validates multiple relative calls in one region, including backward call after spacing. Risks/study: compact reach-and-label regression input.
