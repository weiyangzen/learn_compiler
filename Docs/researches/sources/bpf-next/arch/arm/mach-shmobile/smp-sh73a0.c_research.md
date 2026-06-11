# Research: sources/bpf-next/arch/arm/mach-shmobile/smp-sh73a0.c

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-shmobile/smp-sh73a0.c`
SH73A0 SMP implementation that installs the reset vector through AP/SYSC registers and boots secondary CPUs via CPG wakeup/reset registers depending on current power state. It depends on SCU common code and hardcoded bases for CPG/SYSC/AP; risks are unvalidated `ioremap()` results in the boot path and magic register semantics.
