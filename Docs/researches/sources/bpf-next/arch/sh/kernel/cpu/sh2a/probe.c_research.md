# Research: sources/bpf-next/arch/sh/kernel/cpu/sh2a/probe.c

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/probe.c`
SH-2A CPU probing and cache descriptor setup. It marks all SH-2A CPUs as `CPU_HAS_OP32`, sets subtype-specific FPU/DSP flags, and programs a uniform 4-way 128-set L1 cache geometry copied to icache; this feeds later cache/FPU init in generic CPU code.
