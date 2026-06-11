# Research: sources/binutils-gdb/gold/testsuite/arm_farcall_thumb_thumb.sh

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_farcall_thumb_thumb.sh`
Verifies several Thumb-to-Thumb veneer shapes: default, v5T interworking, v6-M, and v7-M. It is a good study index for architecture-specific stub strategies; note the final v7-M block appears to grep `arm_farcall_thumb_thumb_6m.stdout` again, which looks suspicious.
