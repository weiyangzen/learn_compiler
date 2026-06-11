# Research: sources/binutils-gdb/gas/testsuite/gas/lns/lns-common-1-or1k.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/lns/lns-common-1-or1k.s`
Purpose: OpenRISC variant of the common `.loc` test. Important symbols/config: `l.nop` instructions with the same `.loc` flag sequence as the generic file. Dependencies/integration: ensures OR1K syntax and fixed-width instructions still produce correct line records. Risks/study notes: structurally identical to other `lns-common-1*` files; differences are only target syntax.
