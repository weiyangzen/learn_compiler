# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-required-subsection-3.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-required-subsection-3.s`
Required-subsection input changing `Tag_PAuth_Schema` to `0x0` while keeping BTI/PAC enabled. It is the incompatible-value case for required PAuth ABI metadata. Integration role is to trigger mismatch diagnostics or merge refusal. Risk/study: required subsection semantics are stricter than optional feature bits.
