# Research: sources/bpf-next/lib/raid/xor/loongarch/xor_simd.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/loongarch/xor_simd.c`
- LoongArch SIMD implementation source: instantiates `xor_template.c` twice, once for LSX and once for LASX, by defining per-ISA load/store/XOR macros.
- `LINE_WIDTH` is fixed at 64 bytes, matching cache-line-oriented processing. Study note: this file is mostly preprocessor metaprogramming; the real loop skeleton is shared in `xor_template.c`.
