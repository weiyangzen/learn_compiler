# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-b-section.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-b-section.s`
Far-branch test with two local function targets `bar` and `bar2` in distant section `.foo`. It checks section-based range extension behavior for plain `b`. Study note: multiple targets in one distant section help test veneer reuse/grouping.
