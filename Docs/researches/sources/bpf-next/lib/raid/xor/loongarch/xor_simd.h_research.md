# Research: sources/bpf-next/lib/raid/xor/loongarch/xor_simd.h

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/loongarch/xor_simd.h`
- Interface header exposing LSX/LASX raw SIMD XOR kernels `__xor_{lsx,lasx}_{2..5}` under their respective config guards.
- Separation from glue keeps SIMD instructions out of non-FPU critical sections; the ABI is the standard low-level XOR kernel signature used by `DO_XOR_BLOCKS`.
