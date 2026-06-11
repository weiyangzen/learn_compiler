# Research: sources/binutils-gdb/gas/testsuite/gas/cris/break.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/break.s`
Purpose: range and alias coverage for `break`, including symbolic immediate `breakpoint` and all literals `0..15`. `breakpoint` is defined after use with `.set breakpoint,2`, so the file also checks late constant resolution. Risk: only legal range is tested here; errors live elsewhere.
