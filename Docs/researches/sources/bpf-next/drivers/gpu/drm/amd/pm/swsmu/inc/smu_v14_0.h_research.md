# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v14_0.h

Source group: `group-001601-b721e664aec6`
Grouped report: `Docs/researches/groups/group-001601-b721e664aec6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v14_0.h`
Purpose: common SMU v14 interface/header for newer ASICs. Important symbols are `FEATURE_MASK`, decode externs/macros, DPM/power structs, and `smu_v14_0_*` prototypes for BACO, event waits, media block enablement, OD editing, PPT retrieval, and thermal alert control; dependency is `amdgpu_smu.h`. Integration role is the v14 equivalent of v13 common code; risk is similar ABI coupling to external decode tables plus multiple near-duplicate per-generation interfaces.
