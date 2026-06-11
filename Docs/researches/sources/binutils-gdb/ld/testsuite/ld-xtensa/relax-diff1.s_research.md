# Research: sources/binutils-gdb/ld/testsuite/ld-xtensa/relax-diff1.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-xtensa/relax-diff1.s`
Purpose: Xtensa file with large spaces and several `.byte/.short` label differences after `movi` instructions. Integration role is verifying that relaxation does not silently invalidate small difference fields. Study note: both positive and negative deltas are present.
