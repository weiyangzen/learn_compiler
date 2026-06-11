# Research: sources/bpf-next/lib/raid/xor/powerpc/xor_arch.h

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/powerpc/xor_arch.h`
- PowerPC XOR init policy: registers generic scalar templates and conditionally Altivec.
- `cpu_has_feature(CPU_FTR_ALTIVEC)` gates `xor_block_altivec` under `CONFIG_ALTIVEC`. Study note: unlike x86/alpha forced paths, this backend is benchmarked alongside generics.
