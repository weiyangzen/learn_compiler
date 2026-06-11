# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-bti-1.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-bti-1.s`
AArch64 feature-attribute fixture advertising `Tag_Feature_BTI = 1` plus a tiny call graph. Symbols `_start`, `foo`, and `bar` give the linker executable content to annotate. Integration role is testing propagation of BTI build attributes into final output or combined properties. Risk/study: behavior is about metadata merging, not branch correctness.
