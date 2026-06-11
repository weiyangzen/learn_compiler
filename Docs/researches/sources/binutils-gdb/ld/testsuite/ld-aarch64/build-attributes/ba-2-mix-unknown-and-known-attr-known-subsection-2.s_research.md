# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-2-mix-unknown-and-known-attr-known-subsection-2.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-2-mix-unknown-and-known-attr-known-subsection-2.s`
Second input for the mixed-known/unknown-tag test. It changes unknown tags to `2/4` and values to force merge/disagreement behavior. Depends on the same `.aeabi_*` directives as the prior file. Risk/study: useful for seeing whether unknown-tag namespaces are merged independently of known tags.
