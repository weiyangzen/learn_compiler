# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-back.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-back.s`
Bidirectional far-branch/call fixture. `_start` branches/calls to three distant functions, and those functions branch back to `_start` or `_back`, stressing both forward and backward veneers. Integration role is range-extension robustness across multiple islands. Study note: spaces create carefully separated targets.
