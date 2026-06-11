# Research: sources/binutils-gdb/gold/testsuite/arm_farcall_arm_arm.s

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_farcall_arm_arm.s`
Minimal ARM-to-ARM far call: `_start` does `bl bar`, with comments indicating `.text` and `.foo` are placed far apart by the test harness. It is pure veneer input; the key study point is the intentional section-address separation.
