# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-plt-hidden.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-plt-hidden.s`
Hidden function definition `hidfn` used in garbage-collection/PLT tests. Visibility is the key configuration here. Integration role is making sure hidden functions do not keep or require PLT entries unnecessarily during `--gc-sections`. Study note: section reachability and visibility interact.
