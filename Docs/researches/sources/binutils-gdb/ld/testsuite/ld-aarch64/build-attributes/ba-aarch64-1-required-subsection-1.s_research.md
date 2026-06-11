# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-required-subsection-1.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-required-subsection-1.s`
Required-subsection fixture for `aeabi_pauthabi` plus optional `aeabi_feature_and_bits`. It advertises BTI/PAC features and a required PAuth platform/schema tuple `(0x0, 0x1)`. Integration role is validating required-subsection matching for pointer-auth ABI metadata. Risk is rigid matching: small value changes should be diagnosable.
