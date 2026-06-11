# Research: sources/bpf-next/arch/sparc/kernel/cpu.c

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/kernel/cpu.c`
Purpose: CPU/FPU/PMU identification, `/proc/cpuinfo` generation, and some parity-error counters on SPARC64. Important symbols: `manufacturer_info[]`, `set_cpu_and_fpu()`, `cpuinfo_op`, `cpu_type_probe()`, sun4v chip-name mapping, and exported per-CPU `__cpu_data`. Integration/risk/study: it ties low-level PSR/VER probing to user-visible reporting and PMU naming; the large table is static knowledge and can go stale for unknown implementations.
