# Research: sources/binutils-gdb/ld/testsuite/ld-pe/secidx1.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-pe/secidx1.s`
Large PE `secidx` testcase: creates labels in `.text/.data/.rdata`, then encodes section indices for same-section, next-section, and external labels. Purpose is `IMAGE_REL_*_SECTION` relocation correctness and byte-position sensitivity.
