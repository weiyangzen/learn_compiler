# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/bti-far-3c.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/bti-far-3c.s`
Third segment defining hidden `c_func`, branching back to `a_func`, `b_func`, and `extern_func`, with GNU properties. It completes the three-way far-branch graph for BTI-protected code. Study note: together the trio stresses stub insertion while preserving BTI landing requirements.
