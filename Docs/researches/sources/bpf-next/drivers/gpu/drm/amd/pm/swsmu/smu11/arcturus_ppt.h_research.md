# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/arcturus_ppt.h

Source group: `group-001601-b721e664aec6`
Grouped report: `Docs/researches/groups/group-001601-b721e664aec6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/arcturus_ppt.h`
Purpose: local Arcturus DPM table/type definitions and constants used by the implementation. Important symbols are UMD pstate level constants, `MAX_DPM_NUMBER`, `MAX_PCIE_CONF`, several DPM state/table structs, and `arcturus_set_ppt_funcs`; it depends on `struct smu_context` being visible to consumers. Integration role is internal shape definition for Arcturus policy/state; study note is that these structs are driver-side helpers, separate from PMFW ABI structs.
