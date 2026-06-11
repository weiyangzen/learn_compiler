# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-plt2.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-plt2.s`
Defines `bar` branching to `foo` and `foo` calling hidden `hidfn`. Integration role is secondary call graph for GC/PLT elimination tests. Risk/study: hidden callee visibility should affect PLT necessity.
