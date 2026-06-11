# Research: sources/bpf-next/arch/arm/mach-shmobile/headsmp.S

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-shmobile/headsmp.S`
Shared boot-vector and per-CPU dispatch assembly for multiple SH-Mobile/R-Car variants. Important symbols are `shmobile_boot_vector`, optional `shmobile_boot_vector_gen2`, `shmobile_smp_boot`, `shmobile_smp_sleep`, and the `.bss` arrays `shmobile_smp_mpidr/fn/arg`; risks are reliance on physical reset-vector installation and MPIDR matching correctness.
