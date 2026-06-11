# Research: sources/binutils-gdb/gold/testsuite/arm_farcall_thumb_arm.sh

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_farcall_thumb_arm.sh`
Checks that the output contains both a full interworking veneer (`bx pc`, `nop`, literal load) and a shorter form, plus a separate v5T expectation set. Integration is with the previous source; risk is exact-address dependency.
