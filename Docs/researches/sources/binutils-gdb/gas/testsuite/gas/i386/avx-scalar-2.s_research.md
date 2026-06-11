# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx-scalar-2.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx-scalar-2.s`
Short scalar-move test for `movd/movq` versus `vmovd/vmovq`, under comments indicating `-mavxscalar=256 -msse2avx`. It checks when GAS should emit legacy vs VEX forms and how register/memory forms behave under those options.
