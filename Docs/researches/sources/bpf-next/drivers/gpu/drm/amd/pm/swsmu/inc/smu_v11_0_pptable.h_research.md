# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v11_0_pptable.h

Source group: `group-001601-b721e664aec6`
Grouped report: `Docs/researches/groups/group-001601-b721e664aec6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v11_0_pptable.h`
Purpose: earlier SMU 11.0 PowerPlay table layout, structurally similar to 11.0.7 but with different OD features/settings and optional partial-table exclusion via `SMU_11_0_PARTIAL_PPTABLE`. Important symbols are `SMU_11_0_PP_*` constants, OD enums, `smu_11_0_overdrive_table`, and `smu_11_0_powerplay_table`. Integration role is binary parsing for older v11 firmware; study note is that it differs subtly from 11.0.7 in field set and version constants, so code must not treat the two as interchangeable.
