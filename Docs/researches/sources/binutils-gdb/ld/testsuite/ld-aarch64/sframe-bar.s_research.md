# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/sframe-bar.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/sframe-bar.s`
Small `.cfi_startproc` fragment used for SFrame generation/merge tests, with a conditional branch to `foo`. Integration role is giving the linker a simple unwindable function with a control transfer. Study note: no prologue/epilogue complexity, unlike EH-frame tests.
