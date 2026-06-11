# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/limit-bl.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/limit-bl.s`
Maximum-range `bl` boundary test, analogous to `limit-b.s`. It checks the exact positive edge of `CALL26` reachability. Study note: together they distinguish “still encodable” from the farcall fixtures that require veneers.
