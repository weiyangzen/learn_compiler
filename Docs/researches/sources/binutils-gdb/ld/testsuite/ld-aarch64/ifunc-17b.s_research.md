# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-17b.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-17b.s`
Weak IFUNC definition of `foo` with size 1. It is paired with `ifunc-17a.s`. Integration role is testing precedence/diagnostics when a weak IFUNC competes with a common object symbol. Risk/study: this is a symbol-resolution corner case rather than a relocation one.
