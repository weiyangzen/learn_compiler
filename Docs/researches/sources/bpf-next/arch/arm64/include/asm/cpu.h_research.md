# Research: sources/bpf-next/arch/arm64/include/asm/cpu.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/cpu.h`
Purpose: per-CPU architectural ID register snapshot structures and feature-init declarations. Key symbols: `struct cpuinfo_32bit`, `struct cpuinfo_arm64`, `DECLARE_PER_CPU(cpu_data)`, `cpuinfo_store_*`, `init_cpu_features()`, `update_cpu_features()`. Depends on sysreg collection code elsewhere; integrates with sysfs exposure and feature sanitization. Risks/study: the layout mirrors a large swath of ID registers, so additions track architecture evolution.
