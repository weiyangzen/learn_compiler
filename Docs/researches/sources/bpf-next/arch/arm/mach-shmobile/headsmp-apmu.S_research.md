# Research: sources/bpf-next/arch/arm/mach-shmobile/headsmp-apmu.S

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-shmobile/headsmp-apmu.S`
APMU secondary CPU entry stub: call `secure_cntvoff_init`, then branch to common `secondary_startup`. Its role is a minimal boot trampoline for APMU-based systems, with no local branching beyond timer offset initialization.
