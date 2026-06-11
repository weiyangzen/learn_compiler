# Research: sources/bpf-next/lib/raid/xor/loongarch/xor_arch.h

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/loongarch/xor_arch.h`
- LoongArch init policy for RAID5 XOR: registers generic scalar and prefetch variants, then optional LSX/LASX SIMD templates.
- Comments explain why vector backends are benchmarked alongside scalar ones instead of being forced. Dependencies are CPU feature globals from `<asm/cpu-features.h>` and external `xor_block_lsx` / `xor_block_lasx`.
