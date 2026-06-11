# Research: sources/binutils-gdb/gold/testsuite/arm_farcall_arm_thumb.sh

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_farcall_arm_thumb.sh`
Validates ARM-to-Thumb veneers for default and v5T modes, checking both control instructions and literal words. There is a visible typo: the second half uses `chck` instead of `check`, which is itself a noteworthy test risk if executed literally.
