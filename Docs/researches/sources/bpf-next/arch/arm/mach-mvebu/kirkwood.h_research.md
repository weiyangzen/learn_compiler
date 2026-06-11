# Research: sources/bpf-next/arch/arm/mach-mvebu/kirkwood.h

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-mvebu/kirkwood.h`
Purpose: Kirkwood physical register map constants. Important symbols: `KIRKWOOD_REGS_PHYS_BASE`, `DDR_OPERATION_BASE`, `CPU_CONFIG_PHYS`, `CPU_CONTROL_PHYS`, `MEMORY_PM_CTRL_PHYS`, `CPU_CONFIG_ERROR_PROP`. Integration role: shared base/offset definitions for PM, cpufreq, and MBUS error handling. Risks/study notes: pure hardcoded SoC layout; any mismatch with actual silicon or remap assumptions would break early low-level code.
