# Research: sources/bpf-next/arch/arm/include/asm/cpufeature.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/cpufeature.h`
Purpose: maps ELF HWCAP/HWCAP2 bits into module-loadable CPU feature IDs. Key symbols are `MAX_CPU_FEATURES`, `__hwcap_feature`, `__hwcap2_feature`, `cpu_feature`, and `cpu_have_feature()`. Depends on `hwcap.h` globals and `ilog2`; integration is mainly module autoload/modalias matching for CPU capabilities. Risks/study: only a subset of ARM features are wrapped by `cpu_feature()`, and the split between `elf_hwcap` and `elf_hwcap2` matters.
