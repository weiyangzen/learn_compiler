# Research: sources/bpf-next/arch/csky/kernel/Makefile

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/Makefile`
Build manifest for the C-SKY kernel core. It groups boot/entry, traps, syscall, process, probes, SMP, PMU, ftrace, perf, jump-label, and module objects and removes ftrace flags where required. Integration role is straightforward: this file reveals which subsystems are arch-supported and which are config-gated.
