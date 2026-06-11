# Research: sources/bpf-next/lib/raid6/recov_avx512.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid6/recov_avx512.c`
- AVX512 recovery backend structurally similar to AVX2 but widened to ZMM, with two-data and data+P recovery helpers.
- Exports `raid6_recov_avx512` at priority `3`, above AVX2; dependencies are the vector lookup table layout and full AVX512 feature set. Study note: like the syndrome code, it uses byte-shuffle table lookup rather than arithmetic GF reduction.
