# Research: sources/bpf-next/arch/sh/kernel/cpu/sh2/smp-j2.c

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh2/smp-j2.c`
J2 SMP implementation driven by device tree. It wires up per-CPU IPI message bits, maps cpuid/IPI-trigger MMIO, requests a per-CPU IPI IRQ, starts secondary CPUs via `cpu-release-addr`, and registers `plat_smp_ops` with `CPU_METHOD_OF_DECLARE`; races are managed with `cmpxchg`, but correctness depends on DT resources and the bit-28 IPI trigger convention.
