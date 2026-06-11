# Research: sources/bpf-next/arch/arm/mach-shmobile/common.h

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-shmobile/common.h`
Shared declarations for SH-Mobile boot vectors, SMP hooks, suspend ops, and late init helper. `shmobile_init_late()` is a thin wrapper around `shmobile_suspend_init()`, so this header is the cross-file contract tying timer/SMP/PM code together.
