# Research: sources/bpf-next/arch/loongarch/kernel/proc.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/proc.c`
Purpose: `/proc/cpuinfo` formatting for LoongArch. Important symbol is `show_cpuinfo()`, which prints topology, family/model identifiers, clock/BogoMIPS, ISA flags, feature bits, and watchpoint counts from `cpu_data[]` plus global clocks. Dependencies include CPU feature booleans, system type string, and `seq_file`. Integration role: user-visible diagnostic summary of detected CPU capabilities. Risks/study notes: feature output is presence-only and tied to current kernel feature macros, so it reflects enabled detection fields rather than full raw cpucfg state.
