# Research: sources/bpf-next/lib/raid6/recov_loongarch_simd.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid6/recov_loongarch_simd.c`
- LoongArch LSX/LASX recovery backends for dual-data and data+P failures, vectorizing the same nibble-table method used on x86/NEON.
- Exports `raid6_recov_lsx` and `raid6_recov_lasx` with priorities `1` and `2`; dependencies include `raid6_vgfmul`, zero-page substitution, and `kernel_fpu_begin/end`. Risk: the code is very register-dense and split by ISA width, so it is harder to audit than the scalar reference.
