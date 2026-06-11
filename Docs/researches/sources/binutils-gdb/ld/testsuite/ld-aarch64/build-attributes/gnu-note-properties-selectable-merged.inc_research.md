# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/gnu-note-properties-selectable-merged.inc

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/gnu-note-properties-selectable-merged.inc`
Merged GNU property note include whose enabled bits are selected by `__property_*` macros rather than masked out. It is reusable scaffolding for feature-specific tests. Integration role is property generation under positive selection. Risk/study: unlike the maskable include, default here is zero until a feature macro is defined.
