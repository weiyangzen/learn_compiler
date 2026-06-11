# Research: sources/bpf-next/arch/arm/mach-shmobile/smp-emev2.c

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-shmobile/smp-emev2.c`
Emma Mobile EV2 SMP implementation: writes the shared boot vector address into the SMU register and uses SCU-based common prep plus wakeup IPIs for secondaries. Integration hinges on `shmobile_smp_scu_prepare_cpus()` and fixed SMU/SCU addresses; risk is minimal error recovery if the SMU remap fails.
