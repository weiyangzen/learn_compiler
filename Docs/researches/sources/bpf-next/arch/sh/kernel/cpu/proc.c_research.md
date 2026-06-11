# Research: sources/bpf-next/arch/sh/kernel/cpu/proc.c

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/proc.c`
CPU information reporting for `/proc/cpuinfo`, plus `get_cpu_subtype()`. It maps `CPU_*` enums to strings, renders CPU flags in sync with `asm/cpu-features.h`, prints cache geometry and physical address size, and exposes `cpuinfo_op`; risk is drift between enum/flag tables and actual CPU descriptors.
