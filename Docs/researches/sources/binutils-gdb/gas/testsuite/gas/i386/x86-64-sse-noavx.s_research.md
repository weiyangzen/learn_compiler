# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-sse-noavx.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-sse-noavx.s`
Purpose: positive coverage for SSE/MMX instructions that have no AVX equivalent or are intentionally kept in legacy form. Important items: `cmpxchg16b`, `crc32`, MMX convert/move ops, fences, monitor/mwait, many SSSE3/SSE4 integer ops, `popcnt`, prefetches, and `sfence`. Integration role: ensures legacy SSE-family instructions still assemble correctly without AVX translation. Risks/study notes: a compact inventory of “remain legacy” SIMD/system instructions.
