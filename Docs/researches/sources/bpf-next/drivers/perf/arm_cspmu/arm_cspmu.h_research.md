# Research: sources/bpf-next/drivers/perf/arm_cspmu/arm_cspmu.h

Source group: `group-002968-059ec8e8f360`
Grouped report: `Docs/researches/groups/group-002968-059ec8e8f360_research.md`

## `sources/bpf-next/drivers/perf/arm_cspmu/arm_cspmu.h`
- Purpose: shared definitions for the generic CoreSight PMU driver and vendor backends.
- Important symbols/configuration: register offsets/bitfields (`PMCFGR`, `PMCR`, `PMIIDR`, `PMPIDR*`), helper macros for sysfs attrs, default event/filter format strings, `ARM_CSPMU_EVT_CYCLES_DEFAULT`, max counter constants, and the core structs `arm_cspmu`, `arm_cspmu_impl_ops`, `arm_cspmu_impl_match`, `arm_cspmu_hw_events`.
- Dependencies/integration: imported by the generic driver plus vendor modules; exposes backend registration API and optional ACPI device lookup helper.
- Risks/constraints: `ARM_CSPMU_EVENT_MASK` and filter masks default to full 64-bit, so backends must narrow/validate explicitly; `to_arm_cspmu()` assumes embedding in `struct pmu`; backend ops contract is informal and relies on callers to supply coherent overrides.
- Study notes: this header is the extension ABI for vendor modules; understanding the ops table is enough to follow how `nvidia_cspmu.c` and `ampere_cspmu.c` plug in.
