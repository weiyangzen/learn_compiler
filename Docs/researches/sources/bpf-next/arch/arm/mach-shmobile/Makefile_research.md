# Research: sources/bpf-next/arch/arm/mach-shmobile/Makefile

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-shmobile/Makefile`
Build manifest for SH-Mobile/R-Mobile support: common timer object, per-SoC setup objects, shared SMP stubs, suspend/PM, and `-march=armv7-a` for `setup-rcar-gen2.o`. It expresses object composition and conditional linkage; the main study point is how `cpu-y`, `smp-y`, and `obj-*` combine shared boot/SMP code across several SoC families.
