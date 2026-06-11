# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-no-bti.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-no-bti.s`
Minimal attribute-only negative case with `Tag_Feature_BTI = 0`. No code, just metadata. Integration role is to ensure absence/zero-value BTI state merges as expected. Risk/study: tiny fixtures like this mainly test metadata defaults.
