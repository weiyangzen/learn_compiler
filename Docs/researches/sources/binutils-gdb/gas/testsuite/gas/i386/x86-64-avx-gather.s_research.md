# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-gather.s

Source group: `group-000240-2ffc1fabe4b5`
Grouped report: `Docs/researches/groups/group-000240-2ffc1fabe4b5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-gather.s`
- Purpose: extensive positive test for AVX gather forms (`vgather*`, `vpgather*`) across x/y vector sizes, high registers, many SIB/displacement combinations, and both AT&T and Intel syntaxes.
- Dependencies/integration: depends on the gather-specific memory grammar using XMM/YMM index registers plus syntax-switch correctness via `.intel_syntax noprefix`; main risk is breadth without negative cases, but it is strong as an address-encoding regression corpus.
