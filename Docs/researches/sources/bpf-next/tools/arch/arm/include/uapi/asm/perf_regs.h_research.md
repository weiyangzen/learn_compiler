# Research: sources/bpf-next/tools/arch/arm/include/uapi/asm/perf_regs.h

Source group: `group-004412-36d466d05757`
Grouped report: `Docs/researches/groups/group-004412-36d466d05757_research.md`

## `sources/bpf-next/tools/arch/arm/include/uapi/asm/perf_regs.h`
- Purpose: ARM register enumeration for perf register sampling/userspace tooling.
- Important symbols/configuration: `enum perf_event_arm_regs` from `PERF_REG_ARM_R0` through `PERF_REG_ARM_PC`, ending with `PERF_REG_ARM_MAX`.
- Dependencies: perf/userspace consumers interpreting sampled register sets.
- Integration role: ABI contract for register index ordering.
- Risks: reordering would break perf data interpretation.
- Study notes: pure enumeration header.
