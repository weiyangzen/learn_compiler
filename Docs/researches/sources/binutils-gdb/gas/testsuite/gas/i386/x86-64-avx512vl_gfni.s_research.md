# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512vl_gfni.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512vl_gfni.s`
Purpose: validates `AVX512VL,GFNI` xmm/ymm forms of `vgf2p8affineqb`, `vgf2p8affineinvqb`, and `vgf2p8mulb`. Important items are immediate-controlled affine forms, writemasks, broadcasts, and disp8 boundaries that vary with width. Integration role is exercising GFNI EVEX encodings under VL rather than full zmm; risk/study note: good syntax/tuple coverage, but no zmm or non-EVEX comparison in this file.
