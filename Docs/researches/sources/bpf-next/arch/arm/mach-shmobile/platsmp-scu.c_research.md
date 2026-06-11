# Research: sources/bpf-next/arch/arm/mach-shmobile/platsmp-scu.c

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-shmobile/platsmp-scu.c`
SCU-specific SMP helper layer that installs boot hooks, ioremaps the SCU, enables coherency, and provides generic SCU-based hotplug kill/die operations. `shmobile_smp_scu_prepare_cpus()` is the central entry point; risk is that it assumes one SCU base and reuses it globally for all later hotplug operations.
