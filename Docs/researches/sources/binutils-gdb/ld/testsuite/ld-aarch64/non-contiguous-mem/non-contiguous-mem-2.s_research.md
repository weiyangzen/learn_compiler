# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/non-contiguous-mem/non-contiguous-mem-2.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/non-contiguous-mem/non-contiguous-mem-2.s`
Non-contiguous memory fixture with large `.bss.MY_BUF` and function `foo` loading its address from a literal. Integration role is checking placement of big BSS in sparse regions and relocation generation from text. Study note: the 100 KB size is intended to pressure memory-region selection.
