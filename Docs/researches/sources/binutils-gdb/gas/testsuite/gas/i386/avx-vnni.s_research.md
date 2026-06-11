# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx-vnni.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx-vnni.s`
Macro-based AVX-VNNI test for `vpdpbusd`, `vpdpwssd`, `vpdpbusds`, and `vpdpwssds`, across EVEX/VEX/VEX3 and memory operands, followed by explicit `.noavx512vl`, `.noavx512_vnni`, `.noavx512f`, and `.avx_vnni` state changes. It validates both feature gating and allowed VEX3 encodings.
