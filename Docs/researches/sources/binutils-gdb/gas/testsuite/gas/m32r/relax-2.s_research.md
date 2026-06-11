# Research: sources/binutils-gdb/gas/testsuite/gas/m32r/relax-2.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m32r/relax-2.s`
Purpose: ensures relaxation does not illegally move parallel instructions. Important symbols/config: `bnc label3`, `nop`, `addi ... || addi ...`, `.space 512`. Dependencies/integration: tests interaction between branch expansion and already-packed parallel instructions. Risks/study notes: a subtle scheduling regression guard.
