# Research: sources/binutils-gdb/ld/testsuite/ld-alpha/emptygot.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-alpha/emptygot.s`
Alpha GOT test with `_start` doing `lda $0, foo($29) !gprel` and `foo` in `.sbss`. Integration role is checking behavior when a GOT might otherwise be empty. Risk/study: Alpha GP-relative semantics are the interesting part.
