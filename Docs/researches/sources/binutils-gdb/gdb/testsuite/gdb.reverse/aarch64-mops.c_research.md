# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/aarch64-mops.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/aarch64-mops.c`
AArch64 reverse-exec test for MOPS instructions using inline asm `setp/setm/sete`, `cpyp/cpym/cpye`, and `cpyfp/cpyfm/cpyfe` over `dest`/`source` buffers. Register variables pinned to `x19`-`x22` and comment markers define debugger observation points; risk is architecture- and assembler-support specificity.
