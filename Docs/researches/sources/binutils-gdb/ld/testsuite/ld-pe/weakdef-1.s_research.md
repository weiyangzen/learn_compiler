# Research: sources/binutils-gdb/ld/testsuite/ld-pe/weakdef-1.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-pe/weakdef-1.s`
Weak definition `_wsym` lives in its own data COMDAT-like section; `_start` loads it and returns whether zero. Purpose is PE weak-definition resolution and section selection.
