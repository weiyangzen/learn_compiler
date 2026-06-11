# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-12.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-12.s`
IFUNC test where `foo` references and calls `ifunc`, but `foo` itself is not global. Integration role is further matrix coverage for local/global combinations of caller and IFUNC target. Risk/study: section and binding variations influence whether PLT or direct relocations are used.
