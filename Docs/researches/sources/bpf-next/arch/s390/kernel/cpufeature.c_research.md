# Research: sources/bpf-next/arch/s390/kernel/cpufeature.c

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/cpufeature.c`
- Maps generic `S390_CPU_FEATURE_*` indices to one of three backends: ELF HWCAP bits, STFLE facility bits, or machine-feature bits, and answers them through `cpu_have_feature()`.
- Important data is the static `s390_cpu_features[]` table; dependencies are `<linux/cpufeature.h>`, `elf_hwcap`, and machine/facility helpers. Integration role is module/runtime feature gating with a single arch-specific lookup function.
