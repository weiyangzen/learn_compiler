# Research: sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-hardfp-use-1b.s

Source group: `group-000499-222dd1198ac6`
Grouped report: `Docs/researches/groups/group-000499-222dd1198ac6_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-hardfp-use-1b.s`
Purpose: caller-side object with explicit `.eabi_attribute 27, 3` and `fpv5-d16`. Integration: links against `1a` to test how explicit HardFP-use state merges with inferred FPU capabilities and external call `bl foo`.
