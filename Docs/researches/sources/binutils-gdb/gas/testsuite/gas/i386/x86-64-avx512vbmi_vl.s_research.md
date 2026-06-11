# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512vbmi_vl.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512vbmi_vl.s`
Purpose: validates `AVX512{VBMI,VL}` xmm/ymm encodings for `vpermb`, `vpermi2b`, `vpermt2b`, and `vpmultishiftqb`. Important details are vector-length-specific disp8 limits, mask/zero-mask forms, and broadcasts on `vpmultishiftqb`. Integration role is checking VL-gated EVEX lowering and syntax parity; risk/study note: broad width coverage, but no arch-toggle or invalid-broadcast checks.
