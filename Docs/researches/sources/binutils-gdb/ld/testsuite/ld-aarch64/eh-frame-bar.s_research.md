# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/eh-frame-bar.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/eh-frame-bar.s`
AArch64 CFI fixture for `.eh_frame` merging, defining `__longjmp` with one distinct `.cfi_offset d11, 8` point. It pairs with `eh-frame-foo.s`. Integration role is stressing linker folding/merge of long common CFI instruction prefixes. Risk/study: actual instructions matter less than the CFI stream shape.
