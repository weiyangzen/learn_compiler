# Research: sources/binutils-gdb/gas/testsuite/gas/i386/equ-bad.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/equ-bad.s`
Purpose: negative test for register-valued equates across mode changes. It defines `xBX` as `%ebx`, switches to `.code16` and `.arch i286`, then uses `inc xBX` and `incb (xBX)`; this should expose illegal register aliasing or size mismatch. Risk is stale equate expansion bypassing current-mode validation.
