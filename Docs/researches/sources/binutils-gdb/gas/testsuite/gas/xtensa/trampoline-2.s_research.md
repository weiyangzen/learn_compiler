# Research: sources/binutils-gdb/gas/testsuite/gas/xtensa/trampoline-2.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/trampoline-2.s`
Purpose: large-range trampoline generation stress test with many conditional branches to one label. Important symbols: repeated `.rep 4000 bnez a2,.L1`, huge nop gaps, `.L1: j .L1`. Dependencies/integration: exercises branch trampoline insertion over very large distances. Risks/study: size-heavy testcase for relaxation scalability and correctness.
