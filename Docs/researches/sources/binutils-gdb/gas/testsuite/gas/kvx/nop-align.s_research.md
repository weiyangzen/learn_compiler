# Research: sources/binutils-gdb/gas/testsuite/gas/kvx/nop-align.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/kvx/nop-align.s`
Purpose: tests KVX alignment padding around bundles and raw bytes. Important symbols/config: functions `f` and `g`, `.align 8`, `.align 16`, `.p2align 6`, explicit `.byte 0xFF`, and `;;` bundle terminators. Dependencies/integration: validates how GAS inserts NOP padding without breaking instruction packets. Risks/study notes: the interesting edge is alignment after partial bundle content and after non-instruction data inside `.text`.
