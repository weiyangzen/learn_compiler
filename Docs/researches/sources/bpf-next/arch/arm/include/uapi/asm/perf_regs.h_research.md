# Research: sources/bpf-next/arch/arm/include/uapi/asm/perf_regs.h

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/include/uapi/asm/perf_regs.h`
Purpose: perf register enumeration for ARM userspace tooling/kernel perf ABI. Important symbols/config: `enum perf_event_arm_regs` from `PERF_REG_ARM_R0` through `PERF_REG_ARM_PC` and `MAX`. Dependencies/integration: used by perf sampling/register dumps. Risks/study: ordinal stability matters.
