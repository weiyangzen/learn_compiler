# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-b-none-function.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-b-none-function.s`
Far branch fixture targeting `bar` in a distant `.foo` section without an explicit function type. It checks how the linker treats non-function jump targets when range extension is needed. Study note: symbol type can affect veneer creation and diagnostics.
