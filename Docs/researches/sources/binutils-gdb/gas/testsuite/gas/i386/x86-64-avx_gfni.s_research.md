# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx_gfni.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx_gfni.s`
Purpose: tests non-AVX512 GFNI AVX encodings for xmm/ymm `vgf2p8mulb`, `vgf2p8affineqb`, and `vgf2p8affineinvqb`. Important details are immediate forms, large negative indexed displacements, and simple memory/register alternation in both syntaxes. Integration role is separating AVX GFNI support from AVX-512-specific VL/mask behavior; risk/study note: useful baseline for comparing with the AVX512VL GFNI file.
