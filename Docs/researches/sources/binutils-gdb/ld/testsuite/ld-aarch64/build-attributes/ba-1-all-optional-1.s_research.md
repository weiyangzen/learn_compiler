# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-1-all-optional-1.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-1-all-optional-1.s`
AArch64 build-attributes merge fixture with only optional subsections. Uses `.aeabi_subsection` and `.aeabi_attribute` to define `gnu_testing_ba_{1,2,3,5}_*` values, mixing `uleb128` and `ntbs` encodings. Integrates with a sibling object to test optional-subsection AND/ADD merge behavior. Risk/study: correctness depends on linker attribute-merging rules, not standalone execution.
