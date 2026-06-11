# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx-ifma.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx-ifma.s`
Macro-driven AVX-IFMA coverage for `vpmadd52huq` and `vpmadd52luq` across EVEX/VEX, XMM/YMM, register/memory operands, then explicit arch-state toggles (`.noavx512vl`, `.noavx512ifma`, `.noavx512f`, `.avx_ifma`). This file’s role is to separate base AVX512IFMA behavior from the narrower `avx_ifma` subset; risk is feature-interaction regressions.
