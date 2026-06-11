# Research: sources/bpf-next/arch/loongarch/include/asm/cpufeature.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/cpufeature.h`
Module-loader-facing CPU feature helpers built on ELF HWCAP state. `MAX_CPU_FEATURES`, `cpu_feature(x)`, and `cpu_have_feature()` translate `HWCAP_*` bits from `elf_hwcap` for runtime matching. This integrates user-visible hwcap with module feature checks; study note is that it is separate from kernel-internal `cpu_has_*` feature bits.
