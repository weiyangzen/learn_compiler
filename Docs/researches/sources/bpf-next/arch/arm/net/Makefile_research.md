# Research: sources/bpf-next/arch/arm/net/Makefile

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/net/Makefile`
Purpose: build glue for ARM networking-specific objects. Important symbols/configuration: only `obj-$(CONFIG_BPF_JIT) += bpf_jit_32.o`, so the ARM eBPF JIT is compiled only when JIT is enabled. Dependencies/integration: ties `bpf_jit_32.c` into the arch build. Risks/study notes: no extra per-CPU gating here, so source must internally handle ARM ISA differences.
