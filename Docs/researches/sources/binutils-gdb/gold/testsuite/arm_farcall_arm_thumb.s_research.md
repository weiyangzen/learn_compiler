# Research: sources/binutils-gdb/gold/testsuite/arm_farcall_arm_thumb.s

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_farcall_arm_thumb.s`
ARM-to-Thumb far-call input: `_start` branches to Thumb function `bar` placed far away in `.foo`. The important symbol/configuration is `.thumb_func bar`, which forces interworking veneer generation.
