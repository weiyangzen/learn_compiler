# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx-vex.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx-vex.s`
Parameterized test over several `.arch` states (`default`, `.noavx512vl`, `.noavx512f`, `.avx_vnni`, `.avx_ifma`, `.avx_ne_convert`) that still emits VEX-capable forms like `vpdpbusd`, `vpmadd52luq`, and `vcvtneps2bf16*`. Its role is specifically to verify VEX availability/selection under different feature masks; risk is subtle cross-feature leakage.
