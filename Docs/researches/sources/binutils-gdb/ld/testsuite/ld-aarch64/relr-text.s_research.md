# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/relr-text.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/relr-text.s`
Textrel + RELR fixture where hidden `foo` stores its own address as `.xword foo` in `.text`. Integration role is checking that RELR and `DT_TEXTREL` coexist or are diagnosed properly. Study note: self-reference in executable text is the simplest way to force the condition.
