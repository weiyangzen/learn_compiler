# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-1-mismatch-subsec-props-with-all-optional-1.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-1-mismatch-subsec-props-with-all-optional-1.s`
Negative fixture for subsection-property mismatches. Declares one required `uleb128` subsection and one optional `ntbs` subsection without values, so the linker should diagnose incompatible subsection metadata. Depends on assembler support for `.aeabi_subsection`. Risk/study: this isolates metadata mismatch rather than payload mismatch.
