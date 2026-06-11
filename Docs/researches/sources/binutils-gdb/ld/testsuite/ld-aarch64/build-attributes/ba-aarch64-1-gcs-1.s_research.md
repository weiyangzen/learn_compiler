# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-gcs-1.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-gcs-1.s`
Analog of the BTI attribute test for `Tag_Feature_GCS = 1`. It supplies `_start` and direct calls to give the linker code sections to tag. Integration role is validating Guarded Control Stack feature merging. Study note: same structure as BTI/PAC fixtures, different feature bit.
