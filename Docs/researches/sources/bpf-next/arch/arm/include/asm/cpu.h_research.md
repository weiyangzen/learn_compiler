# Research: sources/bpf-next/arch/arm/include/asm/cpu.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/cpu.h`
Purpose: per-CPU ARM CPU metadata declaration. `struct cpuinfo_arm` currently carries `cpuid` and `loops_per_jiffy` on SMP, and `DECLARE_PER_CPU(cpu_data)` exposes the array. Integration role is low-level scheduler/timekeeping/CPU-identification plumbing. Risk/study: data model is intentionally minimal here.
