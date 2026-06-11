# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/bti-far-3a.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/bti-far-3a.s`
Far-branch BTI-protection fixture defining hidden `a_func` that branches to `b_func` and `extern_func`, then padding by `0x07000000`. Includes merged GNU properties. Integration role is testing BTI-aware veneer generation across huge distances. Study note: hidden symbols and distance both matter.
