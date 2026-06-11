# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-2-mix-unknown-and-known-attr-known-subsection-1.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-2-mix-unknown-and-known-attr-known-subsection-1.s`
Fixture mixing known and unknown attribute tags inside known subsections. Uses tags `0/1` plus unknown `2/3` in both integer and string subsections. Integration role is verifying that unknown tags can coexist with known subsection schemas. Study note: linker behavior here is about preservation/merge of opaque attributes, not instruction code.
