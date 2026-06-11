# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/pie-bind-locally-a.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/pie-bind-locally-a.s`
PIE-local-binding code-side fixture loading `_start` through a GOT low-12 access. Integration role is checking that self-references in PIE can bind locally instead of remaining dynamic. Study note: paired with a data-side reference in `pie-bind-locally-b.s`.
