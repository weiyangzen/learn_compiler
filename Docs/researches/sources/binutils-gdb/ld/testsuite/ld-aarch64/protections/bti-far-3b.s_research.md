# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/bti-far-3b.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/bti-far-3b.s`
Second segment of the far BTI test. Defines hidden `b_func` after 16 MiB of padding, branches to `c_func` and `a_func`, then pads again and includes GNU properties. Integration role is multi-island distance and veneer behavior under BTI. Risk/study: placement is intentionally fragmented.
