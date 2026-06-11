# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-unknown-tag.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-unknown-tag.s`
Small fixture combining known `Tag_Feature_BTI` and raw tag `4` in `aeabi_feature_and_bits`. Integration role is checking tolerance/preservation of unknown tags inside a known subsection. Risk/study: behavior for unknown tags is easy to break when schema tables change.
