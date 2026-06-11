# Research: sources/binutils-gdb/gas/testsuite/gas/i386/cet-ibt-inval.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/cet-ibt-inval.s`
Purpose: negative feature-gating test for CET indirect branch tracking. It enables `.arch .ibt`, uses `endbr32/endbr64`, then disables with `.noibt` and repeats, so the second pair should be rejected. Risk is architecture flags failing to disable already-known mnemonics.
