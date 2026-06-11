# Research: sources/bpf-next/lib/raid6/avx2.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid6/avx2.c`
- x86 AVX2 RAID6 syndrome generation and read-modify-write XOR-syndrome acceleration, with x1/x2/x4 unroll variants.
- Core math is GF(2^8) multiply-by-2 using signed-byte compare plus `0x1d` reduction, expressed in YMM ops; integration objects are `raid6_avx2x1`, `raid6_avx2x2`, and `raid6_avx2x4`. Risks are strict AVX2/AVX feature dependence, heavy inline asm, and non-temporal stores that assume large aligned streams.
