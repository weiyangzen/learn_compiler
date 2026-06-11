# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/erratum843419-near.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/erratum843419-near.s`
Near-range companion to the previous file, using `_start + 0x8000` instead of a huge offset. Integration role is distinguishing the threshold at which the erratum logic applies. Risk/study: exact offset choice matters more than program semantics.
