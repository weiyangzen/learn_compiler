# Research: sources/binutils-gdb/gold/testsuite/arm_farcall_arm_arm.sh

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_farcall_arm_arm.sh`
Checks that the far ARM call is rewritten to an `ldr pc, [pc, #-4]` veneer with the expected literal target address. It integrates the previous assembly and is sensitive to exact stub encoding.
