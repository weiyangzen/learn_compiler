# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-group.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-group.s`
Grouped-section range-extension test. `_start` and `end` live in `.text.t1`/`.text.t4` separated by two 64 MiB filler sections, forcing both directions of `bl` across large grouped ranges. Integration role is veneer insertion across section groups. Risk/study: output section grouping strategy matters.
