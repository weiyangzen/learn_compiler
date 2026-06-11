# Research: sources/bpf-next/arch/arm/include/asm/arm_pmuv3.h

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/include/asm/arm_pmuv3.h`
Purpose: ARM32 PMUv3 register definitions and inline accessors.

Important symbols/configuration: Extensive CP15 aliases for PMU system registers and event counters, helper switch macros `read_pmevcntrn()/write_pmevcntrn()/write_pmevtypern()`, PMU version helpers (`read_pmuver`, `pmuv3_implemented`, `is_pmuv3p4/p5/p9`), and wrappers for enabling/disabling counters/interrupts. KVM/ICNTR-related helpers are stubs on 32-bit ARM.

Dependencies/integration: Used by perf/PMU code and any ARM32 PMUv3 consumers.

Risks/study notes: Many features are intentionally unavailable on ARM32 and stubbed out. The `PMEVN_SWITCH` macro expansion is external, so indexing behavior depends on definitions in included headers.
