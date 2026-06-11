# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/thumb-bx-pc.S

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/thumb-bx-pc.S`
Purpose: ARM/Thumb testcase for PC adjustment when executing `bx pc` from Thumb mode. Important config is `.thumb` entry followed by `.code 32` after `bx pc`; the study point is interworking state/PC correction, not function logic.
