# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-wig.s

Source group: `group-000240-2ffc1fabe4b5`
Grouped report: `Docs/researches/groups/group-000240-2ffc1fabe4b5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-wig.s`
- Purpose: broad test of AVX WIG-class instructions where the W bit is ignored, spanning arithmetic, AES, converts, moves, pack/unpack, compare, and extraction/insertion, plus a few `{store}` annotations.
- Dependencies/integration: depends on the encoder picking legal WIG encodings irrespective of operand width semantics; risk is complexity, but it is a focused regression corpus for a subtle encoding class.
