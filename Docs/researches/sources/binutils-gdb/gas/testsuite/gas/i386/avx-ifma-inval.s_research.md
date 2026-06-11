# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx-ifma-inval.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx-ifma-inval.s`
Negative AVX-IFMA test with `.arch .noavx512ifma`, then masked XMM and ZMM forms of `vpmadd52huq`. The point is rejection under disabled feature flags and illegal width/masking combinations.
