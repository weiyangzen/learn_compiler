# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/i386-sse-reverse.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/i386-sse-reverse.c`
SSE/SSSE3/SSE4 reverse corpus using local buffers loaded into `xmm` registers and a range of packed/scalar instructions. Functions `sse_test`, `ssse3_test`, and `sse4_test` segment the instruction families; risk is ISA availability and compiler/assembler compatibility.
