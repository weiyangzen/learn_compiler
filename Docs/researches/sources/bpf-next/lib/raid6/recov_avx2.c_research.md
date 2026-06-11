# Research: sources/bpf-next/lib/raid6/recov_avx2.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid6/recov_avx2.c`
- AVX2-accelerated RAID6 recovery backend for two-data and data+P failure cases, using `raid6_vgfmul` nibble tables and YMM shuffles instead of scalar table loads.
- Integration object is `raid6_recov_avx2`; dependencies include the already-selected `raid6_call.gen_syndrome()` and x86 FPU state management. Risk: separate 32-bit and 64-bit asm paths increase maintenance burden.
