# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-vnni-int8.s

Source group: `group-000240-2ffc1fabe4b5`
Grouped report: `Docs/researches/groups/group-000240-2ffc1fabe4b5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-vnni-int8.s`
- Purpose: positive AVX-VNNI-INT8 coverage for `vpdpbssd[s]`, `vpdpbsud[s]`, and `vpdpbuud[s]`, again across XMM/YMM, memory, displacement edges, and Intel syntax.
- Dependencies/integration: same role as the INT16 file but for byte-dot-product families; study note is the systematic signed/unsigned matrix built into mnemonic naming.
