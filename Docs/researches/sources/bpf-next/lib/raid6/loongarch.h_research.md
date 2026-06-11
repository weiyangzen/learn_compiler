# Research: sources/bpf-next/lib/raid6/loongarch.h

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid6/loongarch.h`
- LoongArch RAID6 portability header: abstracts kernel/user-space SIMD capability checks and FPU guards.
- In-kernel it includes `<asm/cpu-features.h>` and `<asm/fpu.h>`; in userspace it maps to `getauxval(AT_HWCAP)` and no-op FPU guards. Integration role: shared by LoongArch syndrome and recovery files.
