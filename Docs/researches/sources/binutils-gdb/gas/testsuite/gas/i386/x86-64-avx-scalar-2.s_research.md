# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-scalar-2.s

Source group: `group-000240-2ffc1fabe4b5`
Grouped report: `Docs/researches/groups/group-000240-2ffc1fabe4b5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx-scalar-2.s`
- Purpose: scalar move-focused AVX test for the `-mavxscalar=256 -msse2avx` mode combination, covering legacy `movd/movq` and VEX `vmovd/vmovq` register/memory/GPR transfers.
- Dependencies/integration: checks scalar instruction promotion/translation behavior rather than arithmetic semantics; study note is the deliberate inclusion of both legacy and VEX spellings for the same data-move families.
