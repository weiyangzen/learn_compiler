# Research: sources/bpf-next/arch/arm64/include/asm/apple_m1_pmu.h

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/include/asm/apple_m1_pmu.h`
- Purpose: Register definitions and bitfields for Apple M1 implementation-defined PMU counters and controls.
- Important symbols: `SYS_IMP_APL_PMC*`, `SYS_IMP_APL_PMCR*`, `SYS_IMP_APL_PMESR*`, `SYS_IMP_APL_PMSR_EL1`, and associated enable/filter/overflow masks. Dependencies include `sys_reg()` encoding and generic bit macros. Study note: this is purely a hardware contract header; semantics rely on Apple PMU driver code elsewhere.
