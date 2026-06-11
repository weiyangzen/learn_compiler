# Research: sources/binutils-gdb/gas/testsuite/gas/i386/branch.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/branch.s`
Purpose: tiny syntax test for predicted conditional jumps `jz,pt` and `jz,pn`. The only integration role is parsing the branch-prediction suffix syntax in AT&T mode. Risk is grammar drift because these forms are easy to break while changing comma-token handling.
