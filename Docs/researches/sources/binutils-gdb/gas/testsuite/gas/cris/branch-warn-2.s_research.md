# Research: sources/binutils-gdb/gas/testsuite/gas/cris/branch-warn-2.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/branch-warn-2.s`
Purpose: same warning path as above, but with a long forward in-section target created by `.space 32768,0`. Key symbol is `long_forward`; the warning confirms size-based relaxation, not unresolved-symbol handling. Risk/study: threshold behavior is distance-sensitive.
