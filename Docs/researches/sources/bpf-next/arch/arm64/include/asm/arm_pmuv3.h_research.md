# Research: sources/bpf-next/arch/arm64/include/asm/arm_pmuv3.h

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/include/asm/arm_pmuv3.h`
- Purpose: Inline accessors for architectural PMUv3 registers and feature queries.
- Important symbols/config: `read_pmevcntrn`, `write_pmevcntrn`, `write_pmevtypern`, `read_pmuver`, `pmuv3_has_icntr`, `write_pmcr`, `read_pmccntr`, `read_pmceid*`, and version predicates `is_pmuv3p4/p5/p9`. Dependencies include `PMEVN_SWITCH`, cpufeatures, sysreg access, and KVM host headers. Study note: all event-counter indexed access relies on the macro switch expansion, so supported counter count is compile-time encoded elsewhere.
